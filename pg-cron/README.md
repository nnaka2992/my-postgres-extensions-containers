# pg-cron

`ghcr.io/nnaka2992/pg-cron`: [pg_cron](https://github.com/citusdata/pg_cron)
1.6.8 for PostgreSQL 18 on Debian trixie, from the PGDG apt repository. Tags
are described in the [top-level README](../README.md#tags).

CloudNativePG does not ship pg_cron because two of its source files are under
the Vixie-Cron license, which is not on the CNCF license allowlist.

## With CloudNativePG

Add the image to the Cluster's `.spec.postgresql.extensions`, as
CloudNativePG's image volume extensions page shows (CloudNativePG 1.27 or
later, PostgreSQL 18 or later). Then set:

- `shared_preload_libraries`: `pg_cron`.
- `cron.database_name`: the one database where pg_cron keeps its jobs.
  `CREATE EXTENSION pg_cron` succeeds only in that database. Jobs for other
  databases are scheduled from it with `cron.schedule_in_database`.
- `cron.use_background_workers`: `"on"`. By default pg_cron connects to
  `localhost`, and CloudNativePG's `pg_hba.conf` asks that connection for a
  password. Each running job takes one of `max_worker_processes`.

## With Docker

The official PostgreSQL image with the extension image mounted (Docker 28 or
later, or Podman). CI runs this as its smoke test.

```sh
docker pull ghcr.io/nnaka2992/pg-cron:1.6.8-18-trixie
docker run -d --name postgres \
  --mount type=image,source=ghcr.io/nnaka2992/pg-cron:1.6.8-18-trixie,target=/extensions/pg_cron \
  -e POSTGRES_PASSWORD=postgres \
  postgres:18.7-trixie \
  -c 'extension_control_path=$system:/extensions/pg_cron/share' \
  -c 'dynamic_library_path=$libdir:/extensions/pg_cron/lib' \
  -c shared_preload_libraries=pg_cron \
  -c cron.database_name=postgres
```

Once the server accepts connections:

```sh
docker exec postgres psql -U postgres -c 'CREATE EXTENSION pg_cron'
```
