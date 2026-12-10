# my-postgres-extensions-containers

Extension images for [CloudNativePG's image volume
extensions](https://cloudnative-pg.io/documentation/current/imagevolume_extensions/),
for extensions that CloudNativePG's
[postgres-extensions-containers](https://github.com/cloudnative-pg/postgres-extensions-containers)
does not ship. Each image is `FROM scratch` and holds one extension, laid out
as CloudNativePG mounts it: shared libraries in `/lib`, control and SQL files
in `/share/extension`, and the licenses of what it contains in `/licenses`.

| Image | Extension | PostgreSQL | Distribution |
| :--- | :--- | :--- | :--- |
| `ghcr.io/nnaka2992/pg-cron` ([`pg-cron/`](pg-cron)) | [pg_cron](https://github.com/citusdata/pg_cron) 1.6.8, from the PGDG apt repository | 18 | Debian trixie |
| `ghcr.io/nnaka2992/pg-bigm` ([`pg-bigm/`](pg-bigm)) | [pg_bigm](https://github.com/pgbigm/pg_bigm) 1.2-20261118, built from source | 18 | Debian trixie |

CloudNativePG does not ship pg_cron because two of its source files are under
the Vixie-Cron license, which is not on the CNCF license allowlist. PGDG
has no pg_bigm package for Debian trixie, so its image is built from the
upstream release with the base image's PostgreSQL headers.

## Tags

- `<extension version>-<PostgreSQL major>-<distribution>`, such as
  `1.6.8-18-trixie` or `1.2-20261118-18-trixie`: the latest build.
- `<extension version>-<hash>-<PostgreSQL major>-<distribution>`: one build,
  never moved. `<hash>` is taken from the files of the image's directory, so
  it changes only when the build does. Pin this tag or its digest.

Images are built and tested on every pull request, and pushed from `main`.

## pg_cron with CloudNativePG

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

## pg_cron with Docker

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

## pg_bigm with CloudNativePG

Add the image to the Cluster's `.spec.postgresql.extensions`, as
CloudNativePG's image volume extensions page shows (CloudNativePG 1.27 or
later, PostgreSQL 18 or later). pg_bigm needs no `shared_preload_libraries`
entry. Then, in each database that uses it:

```sql
CREATE EXTENSION pg_bigm;
CREATE INDEX ON documents USING gin (body gin_bigm_ops);
SELECT * FROM documents WHERE body LIKE likequery('全文検索');
```

## pg_bigm with Docker

As with pg_cron; CI runs this as its smoke test.

```sh
docker pull ghcr.io/nnaka2992/pg-bigm:1.2-20261118-18-trixie
docker run -d --name postgres \
  --mount type=image,source=ghcr.io/nnaka2992/pg-bigm:1.2-20261118-18-trixie,target=/extensions/pg_bigm \
  -e POSTGRES_PASSWORD=postgres \
  postgres:18.7-trixie \
  -c 'extension_control_path=$system:/extensions/pg_bigm/share' \
  -c 'dynamic_library_path=$libdir:/extensions/pg_bigm/lib'
```

Once the server accepts connections:

```sh
docker exec postgres psql -U postgres -c 'CREATE EXTENSION pg_bigm'
```

## License

The build files are under the [MIT License](LICENSE). Each image carries the
licenses of what it contains under `/licenses`.
