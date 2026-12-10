# pg-bigm

`ghcr.io/nnaka2992/pg-bigm`: [pg_bigm](https://github.com/pgbigm/pg_bigm)
1.2-20261118 for PostgreSQL 18 on Debian trixie. Tags are described in the
[top-level README](../README.md#tags).

PGDG has no pg_bigm package for Debian trixie, so this image is built from
the upstream release with the base image's PostgreSQL headers.

## With CloudNativePG

Add the image to the Cluster's `.spec.postgresql.extensions`, as
CloudNativePG's image volume extensions page shows (CloudNativePG 1.27 or
later, PostgreSQL 18 or later). pg_bigm needs no `shared_preload_libraries`
entry. Then, in each database that uses it:

```sql
CREATE EXTENSION pg_bigm;
CREATE INDEX ON documents USING gin (body gin_bigm_ops);
SELECT * FROM documents WHERE body LIKE likequery('全文検索');
```

## With Docker

The official PostgreSQL image with the extension image mounted (Docker 28 or
later, or Podman). CI runs this as its smoke test.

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
