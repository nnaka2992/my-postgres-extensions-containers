# my-postgres-extensions-containers

Extension images for [CloudNativePG's image volume
extensions](https://cloudnative-pg.io/documentation/current/imagevolume_extensions/),
for extensions that CloudNativePG's
[postgres-extensions-containers](https://github.com/cloudnative-pg/postgres-extensions-containers)
does not ship. Each image is `FROM scratch` and holds one extension, laid out
as CloudNativePG mounts it: shared libraries in `/lib`, control and SQL files
in `/share/extension`, and the licenses of what it contains in `/licenses`.
Each image's directory has a README on why it is here and how to use it with
CloudNativePG and Docker.

| Image | Extension | PostgreSQL | Distribution |
| :--- | :--- | :--- | :--- |
| `ghcr.io/nnaka2992/pg-cron` ([`pg-cron/`](pg-cron)) | [pg_cron](https://github.com/citusdata/pg_cron) 1.6.8, from the PGDG apt repository | 18 | Debian trixie |
| `ghcr.io/nnaka2992/pg-bigm` ([`pg-bigm/`](pg-bigm)) | [pg_bigm](https://github.com/pgbigm/pg_bigm) 1.2-20261118, built from source | 18 | Debian trixie |
| `ghcr.io/nnaka2992/pg-textsearch` ([`pg-textsearch/`](pg-textsearch)) | [pg_textsearch](https://github.com/timescale/pg_textsearch) 1.6.1, from the PGDG apt repository | 18 | Debian trixie |
| `ghcr.io/nnaka2992/pgmq` ([`pgmq/`](pgmq)) | [pgmq](https://github.com/pgmq/pgmq) 1.13.2, from the upstream release | 18 | Debian trixie |
| `ghcr.io/nnaka2992/timescaledb` ([`timescaledb/`](timescaledb)) | [TimescaleDB](https://github.com/timescale/timescaledb) 2.32.3 with its [Timescale-licensed](timescaledb#license) features, from Timescale's apt repository | 18 | Debian trixie |

## Tags

- `<extension version>-<PostgreSQL major>-<distribution>`, such as
  `1.6.8-18-trixie` or `1.2-20261118-18-trixie`: the latest build.
- `<extension version>-<hash>-<PostgreSQL major>-<distribution>`: one build,
  never moved. `<hash>` is taken from the files of the image's directory
  other than its README, so it changes only when the build does. Pin this
  tag or its digest.

Images are built and tested on every pull request, and pushed from `main`.

## License

The build files are under the [MIT License](LICENSE). Each image carries the
licenses of what it contains under `/licenses`.
