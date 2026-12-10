# BookOrbit Lite deployment profile

This file is an opt-in resource profile for small self-hosted hosts. It layers on top of the upstream `docker-compose.yml`; it does not replace the upstream deployment or alter the PostgreSQL schema.

## Start

Build the image from the `lite` branch first:

```bash
docker build -t bookorbit-lite:local .
```

Then start the existing upstream stack with the Lite overlay:

```bash
docker compose -f docker-compose.yml -f docker-compose.lite.yml up -d
```

Keep the normal `.env` file and required secrets from the upstream installation guide. This overlay does not introduce new secret values.

## Initial limits

| Setting | Lite default | Purpose |
|---|---:|---|
| `LITE_NODE_MAX_OLD_SPACE_SIZE` | `256` MiB | Sets `NODE_MAX_OLD_SPACE_SIZE` for this profile; process RSS can be higher. |
| `DB_POOL_MAX` | `3` | Limits PostgreSQL connections opened by the app. |
| `BULK_RUNS_MAX_CONCURRENT` | `1` | Serializes background bulk runs. |
| `FILE_WRITE_MAX_CONCURRENT_WRITES` | `1` | Limits concurrent file writes. |
| `COVER_SLOTS_BACKFILL_MODE` | `skip` | Avoids automatic cover-slot backfill at startup. |
| PostgreSQL `shared_buffers` | `64MB` | Lowers the PostgreSQL shared buffer allocation. |
| PostgreSQL `max_connections` | `12` | Keeps server-side connection capacity modest. |
| PostgreSQL `work_mem` | `2MB` | Limits per-operation sort/hash memory defaults. |
| PostgreSQL `maintenance_work_mem` | `32MB` | Reduces maintenance memory allocation. |

The overlay uses the locally built `bookorbit-lite:local` image by default. Set `LITE_APP_IMAGE` to use another image tag. The upstream `.env.example` sets `NODE_MAX_OLD_SPACE_SIZE=2048`, so this profile deliberately uses the separate `LITE_NODE_MAX_OLD_SPACE_SIZE` variable; it will not silently inherit that upstream 2048 MiB setting. The other app-level values can be overridden in `.env` or the shell. PostgreSQL settings can be changed by editing `docker-compose.lite.yml`.

## Important limitations

- This first profile only reduces runtime resource ceilings and background concurrency. It does **not** yet remove optional NestJS modules from the application graph.
- It does **not** yet implement a native Alist/OpenList WebDAV storage provider. The upstream scanner and book services still assume filesystem paths.
- It does **not** prove the full application fits the existing RackNerd VPS. Measure idle RSS, scan-time peak RSS, PostgreSQL RSS, swap activity, and the existing services together on the Mac mini first; only then run a controlled VPS coexistence test.
- `NODE_MAX_OLD_SPACE_SIZE` caps V8 old-space, not total container memory. Native allocations, buffers, and mapped files add to process RSS.
- The overlay does not set hard container memory limits yet, to avoid an unmeasured OOM loop that could interrupt the existing VPS services.

To return to the upstream Compose profile, run the same command with only `-f docker-compose.yml` (do not delete the `data/` directory).
