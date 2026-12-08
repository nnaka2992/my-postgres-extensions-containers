# my-postgres-extensions-containers

Extension images for [CloudNativePG's image volume
extensions](https://cloudnative-pg.io/documentation/current/imagevolume_extensions/),
for extensions that CloudNativePG's
[postgres-extensions-containers](https://github.com/cloudnative-pg/postgres-extensions-containers)
does not ship. Each image is `FROM scratch` and holds one extension, laid out
as CloudNativePG mounts it: shared libraries in `/lib`, control and SQL files
in `/share/extension`, and the Debian copyright files in `/licenses`.

| Image | Extension | PostgreSQL | Distribution |
| :--- | :--- | :--- | :--- |
| `ghcr.io/nnaka2992/pg-cron` ([`pg-cron/`](pg-cron)) | [pg_cron](https://github.com/citusdata/pg_cron) 1.6.8, from the PGDG apt repository | 18 | Debian trixie |

CloudNativePG does not ship pg_cron because two of its source files are under
the Vixie-Cron license, which is not on the CNCF license allowlist.

## Tags

- `<extension version>-<PostgreSQL major>-<distribution>`, such as
  `1.6.8-18-trixie`: the latest build.
- `<extension version>-<hash>-<PostgreSQL major>-<distribution>`: one build,
  never moved. `<hash>` is taken from the files of the image's directory, so
  it changes only when the build does. Pin this tag or its digest.

Images are built and tested on every pull request, and pushed from `main`.

## pg_cron with CloudNativePG

CloudNativePG 1.27 or later, PostgreSQL 18 or later, and a Kubernetes cluster
with image volumes are required.

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: example
spec:
  imageName: ghcr.io/cloudnative-pg/postgresql:18-minimal-trixie
  instances: 1
  storage:
    size: 1Gi
  postgresql:
    shared_preload_libraries:
      - pg_cron
    parameters:
      cron.database_name: app
      cron.use_background_workers: "on"
    extensions:
      - name: pg_cron
        image:
          reference: ghcr.io/nnaka2992/pg-cron:1.6.8-18-trixie
```

- `cron.database_name` names the one database where pg_cron keeps its jobs.
  `CREATE EXTENSION pg_cron` succeeds only in that database; jobs for other
  databases are scheduled from it with `cron.schedule_in_database`.
- `cron.use_background_workers` runs jobs in background workers. By default
  pg_cron connects to `localhost` instead, and CloudNativePG's `pg_hba.conf`
  asks that connection for a password. Each running job takes one of
  `max_worker_processes`.

Then create the extension in that database, for example with a `Database`
resource:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Database
metadata:
  name: example-app
spec:
  name: app
  owner: app
  cluster:
    name: example
  extensions:
    - name: pg_cron
```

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

## License

The build files are under the [MIT License](LICENSE). Each image carries the
licenses of what it contains under `/licenses`.
