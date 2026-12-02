# Runner for the homelab node upgrades (astrobot7/docker-compose: ansible/upgrade.yml, Jobs
# created by n8n in k8s/pandora/system-upgrade). ansible-core, kubectl, ssh, curl and jq; no
# playbooks baked in: run-upgrade fetches the repo from Flux's source-controller at start.
# amd64 too, so the Jobs can run on hermes as well as pandora and nfs.
# PLATFORMS=linux/amd64,linux/arm64
ARG BASE=python:3.15-slim-trixie@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e
FROM $BASE
# ansible-core version (also the image tag)
ARG VERSION=2.22.0
ARG KUBECTL_VERSION=v1.37.2
ARG KUBECTL_SHA256_amd64=c04487523e7aa7d1493f7808174c899db93d7a9cf57531420cd76b9bd415f8f4
ARG KUBECTL_SHA256_arm64=fcc16f63186659d9722014b7e02d5fdd2d4e669cb8c0ab66365d7d3b8ba03509
ARG TARGETARCH
SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

RUN apt-get update \
 && apt-get install -y --no-install-recommends openssh-client curl jq ca-certificates \
 && rm -rf /var/lib/apt/lists/* \
 && curl -fsSL -o /usr/local/bin/kubectl "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl" \
 && sum_var="KUBECTL_SHA256_${TARGETARCH}" \
 && echo "${!sum_var}  /usr/local/bin/kubectl" | sha256sum -c - \
 && chmod 0755 /usr/local/bin/kubectl \
 && pip install --no-cache-dir "ansible-core==${VERSION}" \
 && useradd --uid 1000 --create-home runner

COPY --chmod=0755 run-upgrade /usr/local/bin/run-upgrade
USER 1000
WORKDIR /home/runner
ENTRYPOINT ["run-upgrade"]
