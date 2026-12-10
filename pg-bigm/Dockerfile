# pg_bigm, laid out as CloudNativePG mounts an image volume extension:
# /lib and /share/extension, with the upstream LICENSE under /licenses.
# The workflow reads the extension version, the PostgreSQL major and the
# distribution for the tags from the lines below.
# postgres:18.7-trixie of 2026-11-20; pg_bigm 1.2-20261118 of 2026-11-17,
# built from its GitHub release tag: PGDG has no package of it for trixie.
# The server headers are those of the base image's PostgreSQL, 18.7: pg_bigm
# needs 18.2 or later headers for its fix of truncated multibyte strings.
# libicu-dev: the server headers include ICU's.
FROM docker.io/library/postgres:18.7-trixie@sha256:eb63372c1e05c755f55fa30cbd07aecc443676fc6c0fa90b9002d01537841e1a AS builder
ARG PG_BIGM_VERSION=1.2-20261118
RUN apt-get update \
 && apt-get install -y --no-install-recommends gcc libc6-dev libicu-dev make postgresql-server-dev-18=18.7-1.pgdg13+5 \
 && rm -rf /var/lib/apt/lists/*
ADD --checksum=sha256:7bd01796351ade57f8faad1587be27cfaa0a5785f3d6cadc36631a4abaa0ec09 \
    https://github.com/pgbigm/pg_bigm/archive/refs/tags/v${PG_BIGM_VERSION}.tar.gz /src/pg_bigm.tar.gz
# with_llvm=no: no JIT bitcode, which PostgreSQL reads only from its own
# $libdir, never from an extension image.
RUN mkdir /src/pg_bigm \
 && tar -xzf /src/pg_bigm.tar.gz --strip-components=1 -C /src/pg_bigm \
 && make -C /src/pg_bigm USE_PGXS=1 with_llvm=no

# What PostgreSQL loads: the library and the control and SQL files (the
# Makefile's MODULE_big, EXTENSION and DATA).
FROM scratch
COPY --from=builder /src/pg_bigm/LICENSE /licenses/pg_bigm/
COPY --from=builder /src/pg_bigm/pg_bigm.so /lib/
COPY --from=builder /src/pg_bigm/pg_bigm.control /src/pg_bigm/pg_bigm--*.sql /share/extension/
USER 65532:65532
