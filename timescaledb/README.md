# timescaledb

`ghcr.io/nnaka2992/timescaledb`:
[TimescaleDB](https://github.com/timescale/timescaledb) 2.32.3 for PostgreSQL
18 on Debian trixie, from Timescale's apt repository. Tags are described in
the [top-level README](../README.md#tags).

CloudNativePG ships `timescaledb-oss`, the Apache 2.0 edition, which refuses
continuous aggregates, the columnstore, `time_bucket_gapfill`, jobs and
policies. This image has them.

## License

The library with `-tsl` in its name is under the
[Timescale License](https://github.com/timescale/timescaledb/blob/main/tsl/LICENSE-TIMESCALE),
which is not an open source license. Among other things it does not allow
offering TimescaleDB to others as a database service. Using this image is
subject to it. The rest is under the Apache License 2.0. The image holds
Timescale's binaries unmodified, and the license texts in
`/licenses/timescaledb`.

## With CloudNativePG

Add the image to the Cluster's `.spec.postgresql.extensions`, as
CloudNativePG's image volume extensions page shows (CloudNativePG 1.27 or
later, PostgreSQL 18 or later). Then add `timescaledb` to
`shared_preload_libraries`, and in each database that uses it:

```sql
CREATE EXTENSION timescaledb;
```

`timescaledb.telemetry_level: "off"` in `parameters` turns off telemetry.

## With Docker

The official PostgreSQL image with the extension image mounted (Docker 28 or
later, or Podman). CI runs this as its smoke test.

```sh
docker pull ghcr.io/nnaka2992/timescaledb:2.32.3-18-trixie
docker run -d --name postgres \
  --mount type=image,source=ghcr.io/nnaka2992/timescaledb:2.32.3-18-trixie,target=/extensions/timescaledb \
  -e POSTGRES_PASSWORD=postgres \
  postgres:18.7-trixie \
  -c 'extension_control_path=$system:/extensions/timescaledb/share' \
  -c 'dynamic_library_path=$libdir:/extensions/timescaledb/lib' \
  -c shared_preload_libraries=timescaledb
```

Once the server accepts connections:

```sh
docker exec postgres psql -U postgres -c 'CREATE EXTENSION timescaledb'
```
