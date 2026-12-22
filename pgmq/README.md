# pgmq

`ghcr.io/nnaka2992/pgmq`: [pgmq](https://github.com/pgmq/pgmq) 1.13.2 for
PostgreSQL 18 on Debian trixie. Tags are described in the
[top-level README](../README.md#tags).

PGDG has no pgmq package, so this image is made from the upstream release.
pgmq is SQL only: the image has no `/lib`.

## With CloudNativePG

Add the image to the Cluster's `.spec.postgresql.extensions`, as
CloudNativePG's image volume extensions page shows (CloudNativePG 1.27 or
later, PostgreSQL 18 or later). pgmq needs no `shared_preload_libraries`
entry. Then, in each database that uses it:

```sql
CREATE EXTENSION pgmq;
SELECT pgmq.create('jobs');
SELECT pgmq.send('jobs', '{"task": "hello"}');
SELECT * FROM pgmq.read('jobs', 30, 1);
```

## With Docker

The official PostgreSQL image with the extension image mounted (Docker 28 or
later, or Podman). CI runs this as its smoke test.

```sh
docker pull ghcr.io/nnaka2992/pgmq:1.13.2-18-trixie
docker run -d --name postgres \
  --mount type=image,source=ghcr.io/nnaka2992/pgmq:1.13.2-18-trixie,target=/extensions/pgmq \
  -e POSTGRES_PASSWORD=postgres \
  postgres:18.7-trixie \
  -c 'extension_control_path=$system:/extensions/pgmq/share'
```

Once the server accepts connections:

```sh
docker exec postgres psql -U postgres -c 'CREATE EXTENSION pgmq'
```
