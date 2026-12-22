# TimescaleDB with its Timescale-licensed (TSL) features, laid out as
# CloudNativePG mounts an image volume extension: /lib and /share/extension,
# with the licenses under /licenses. The workflow reads the extension
# version, the PostgreSQL major and the distribution for the tags from the
# lines below.
# postgres:18.7-trixie of 2026-11-20; TimescaleDB 2.32.3 of 2026-12-10, from
# Timescale's own packages: PGDG's and CloudNativePG's leave out the
# TSL library. The binaries are copied unmodified, which the Timescale
# License asks of a standalone distribution (section 2.1(c)).
FROM docker.io/library/postgres:18.7-trixie@sha256:eb63372c1e05c755f55fa30cbd07aecc443676fc6c0fa90b9002d01537841e1a AS builder
ARG TIMESCALEDB_VERSION=2.32.3
ADD --checksum=sha256:f654aa0a6e266217ff0dfcf9b1ac90fd7dd431f3eeefa98081cc5d262dde57b8 \
    https://packagecloud.io/timescale/timescaledb/debian/pool/trixie/main/t/timescaledb-2-${TIMESCALEDB_VERSION}-postgresql-18/timescaledb-2-loader-postgresql-18_${TIMESCALEDB_VERSION}~debian13-1807_amd64.deb /src/loader.deb
ADD --checksum=sha256:02527238e08b5a06c1fb76b312f672ab55a74d1e1f3aad3b060aa8d8810017b5 \
    https://packagecloud.io/timescale/timescaledb/debian/pool/trixie/main/t/timescaledb-2-${TIMESCALEDB_VERSION}-postgresql-18/timescaledb-2-${TIMESCALEDB_VERSION}-postgresql-18_${TIMESCALEDB_VERSION}~debian13-1807_amd64.deb /src/timescaledb.deb
# The license texts, which the packages only link to.
ADD --checksum=sha256:0378e0948feefd85f579319c74d6e2b671194037f550c7176ef26649d94c895b \
    https://raw.githubusercontent.com/timescale/timescaledb/${TIMESCALEDB_VERSION}/LICENSE /src/licenses/
ADD --checksum=sha256:0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594 \
    https://raw.githubusercontent.com/timescale/timescaledb/${TIMESCALEDB_VERSION}/LICENSE-APACHE /src/licenses/
ADD --checksum=sha256:662ab6f419fbb458ca8802ad8fc8da7b2a79d850f4d0b5194dab78accb581e04 \
    https://raw.githubusercontent.com/timescale/timescaledb/${TIMESCALEDB_VERSION}/NOTICE /src/licenses/
ADD --checksum=sha256:8691e074dcdbc2e5be2f0f888d44a65497d73f3813fbb6bf1411ce26ce907e6d \
    https://raw.githubusercontent.com/timescale/timescaledb/${TIMESCALEDB_VERSION}/tsl/LICENSE-TIMESCALE /src/licenses/
RUN dpkg-deb -x /src/loader.deb /src/root \
 && dpkg-deb -x /src/timescaledb.deb /src/root \
 && chmod 0644 /src/licenses/*

# What PostgreSQL loads: the loader, the Apache-licensed and TSL libraries,
# and the control and SQL files.
FROM scratch
COPY --from=builder /src/licenses/ /licenses/timescaledb/
COPY --from=builder /src/root/usr/lib/postgresql/18/lib/timescaledb*.so /lib/
COPY --from=builder /src/root/usr/share/postgresql/18/extension/timescaledb* /share/extension/
USER 65532:65532
