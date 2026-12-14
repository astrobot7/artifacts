# psql 18 with OAuth (device flow) support: libpq-oauth isn't in Homebrew's libpq. Used to log in
# to the homelab postgres with Pocket-ID:
#   docker run --rm -it ghcr.io/astrobot7/psql "host=... user=... oauth_issuer=... oauth_client_id=..."
ARG BASE=ghcr.io/cloudnative-pg/postgresql:18-minimal-trixie@sha256:219bfbb7aba55a5bb19af7e4969aed6c8c88d1b6e86439a38df66ff3ce84fdcd
FROM $BASE
# Image tag; Docker tags can't hold the `+` of the package version below.
ARG VERSION=18.6-1
ARG PKG_VERSION=18.6-1.pgdg13+2
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends "libpq-oauth=${PKG_VERSION}" \
 && rm -rf /var/lib/apt/lists/*
USER 26
ENTRYPOINT ["psql"]
