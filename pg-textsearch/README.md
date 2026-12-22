# pg-textsearch

`ghcr.io/nnaka2992/pg-textsearch`:
[pg_textsearch](https://github.com/timescale/pg_textsearch) 1.6.1 for
PostgreSQL 18 on Debian trixie, from the PGDG apt repository. Tags are
described in the [top-level README](../README.md#tags).

## With CloudNativePG

Add the image to the Cluster's `.spec.postgresql.extensions`, as
CloudNativePG's image volume extensions page shows (CloudNativePG 1.27 or
later, PostgreSQL 18 or later). Then add `pg_textsearch` to
`shared_preload_libraries`, and in each database that uses it:

```sql
CREATE EXTENSION pg_textsearch;
CREATE INDEX ON documents USING bm25 (body) WITH (text_config = 'english');
SELECT * FROM documents ORDER BY body <@> 'database systems' LIMIT 10;
```

Replicas that serve these queries need `hot_standby_feedback: "on"`, as
upstream's README says.

## With Docker

The official PostgreSQL image with the extension image mounted (Docker 28 or
later, or Podman). CI runs this as its smoke test.

```sh
docker pull ghcr.io/nnaka2992/pg-textsearch:1.6.1-18-trixie
docker run -d --name postgres \
  --mount type=image,source=ghcr.io/nnaka2992/pg-textsearch:1.6.1-18-trixie,target=/extensions/pg_textsearch \
  -e POSTGRES_PASSWORD=postgres \
  postgres:18.7-trixie \
  -c 'extension_control_path=$system:/extensions/pg_textsearch/share' \
  -c 'dynamic_library_path=$libdir:/extensions/pg_textsearch/lib' \
  -c shared_preload_libraries=pg_textsearch
```

Once the server accepts connections:

```sh
docker exec postgres psql -U postgres -c 'CREATE EXTENSION pg_textsearch'
```
