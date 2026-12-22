# pgmq, laid out as CloudNativePG mounts an image volume extension:
# /share/extension, with the upstream LICENSE under /licenses. pgmq is SQL
# only, so there is no /lib. The workflow reads the extension version, the
# PostgreSQL major and the distribution for the tags from the lines below.
# postgres:18.7-trixie of 2026-11-20; pgmq 1.13.2 of 2026-11-18, from its
# GitHub release tag: PGDG has no package of it.
FROM docker.io/library/postgres:18.7-trixie@sha256:eb63372c1e05c755f55fa30cbd07aecc443676fc6c0fa90b9002d01537841e1a AS builder
ARG PGMQ_VERSION=1.13.2
ADD --checksum=sha256:a09f6db254a72a8b240f7071f8adf6540108cd959adf0f7ddfcfa118ee345ccc \
    https://github.com/pgmq/pgmq/archive/refs/tags/v${PGMQ_VERSION}.tar.gz /src/pgmq.tar.gz
# The install script of the current version is a copy of pgmq.sql, as the
# upstream Makefile makes it; nothing is compiled.
RUN mkdir /src/pgmq \
 && tar -xzf /src/pgmq.tar.gz --strip-components=1 -C /src/pgmq \
 && cp /src/pgmq/pgmq-extension/sql/pgmq.sql "/src/pgmq/pgmq-extension/sql/pgmq--${PGMQ_VERSION}.sql"

# What PostgreSQL loads: the control and SQL files (the Makefile's EXTENSION
# and DATA).
FROM scratch
COPY --from=builder /src/pgmq/LICENSE /licenses/pgmq/
COPY --from=builder /src/pgmq/pgmq-extension/pgmq.control /src/pgmq/pgmq-extension/sql/pgmq--*.sql /share/extension/
USER 65532:65532
