# pg_cron, laid out as CloudNativePG mounts an image volume extension:
# /lib and /share/extension, with the package's copyright file under
# /licenses. The workflow reads the extension version, the PostgreSQL major
# and the distribution for the tags from the lines below.
# postgres:18.7-trixie of 2026-11-20; postgresql-18-cron 1.6.8-1.pgdg13+3 of
# 2026-11-10, from the PGDG repository the image already uses.
FROM docker.io/library/postgres:18.7-trixie@sha256:eb63372c1e05c755f55fa30cbd07aecc443676fc6c0fa90b9002d01537841e1a AS builder
RUN apt-get update \
 && apt-get install -y --no-install-recommends postgresql-18-cron=1.6.8-1.pgdg13+3 \
 && rm -rf /var/lib/apt/lists/*

# What PostgreSQL loads of the package (dpkg -L postgresql-18-cron): the
# library and the control and SQL files. Not the JIT bitcode: PostgreSQL
# reads bitcode only from its own $libdir, never from an extension image.
FROM scratch
COPY --from=builder /usr/share/doc/postgresql-18-cron/copyright /licenses/postgresql-18-cron/
COPY --from=builder /usr/lib/postgresql/18/lib/pg_cron.so /lib/
COPY --from=builder /usr/share/postgresql/18/extension/pg_cron* /share/extension/
USER 65532:65532
