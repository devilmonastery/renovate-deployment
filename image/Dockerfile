# renovate: pin Renovate base image
ARG RENOVATE_BASE=ghcr.io/renovatebot/renovate:44.264.1@sha256:35777dd4aa87beee05ba64c7728a2c5e3c70687fdb654909710bac93c697efd1
FROM ${RENOVATE_BASE}

# Pinned inputs. Override on the CLI if needed, e.g.
#   make build GO_VERSION=1.26.7 GO_SHA256=<64-hex>
ARG GO_VERSION=1.27.4
ARG GO_SHA256=7226736c2339719cda28fbf3a54d71aa63bcefe376e98cef00034268dab24840

USER root

RUN apt-get update \
 && apt-get install -y --no-install-recommends make ca-certificates wget \
 && rm -rf /var/lib/apt/lists/*

RUN wget -q -O /tmp/go.tgz "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz" \
 && echo "${GO_SHA256}  /tmp/go.tgz" | sha256sum -c - \
 && tar -C /usr/local -xzf /tmp/go.tgz \
 && rm /tmp/go.tgz

# Renovate's helmv3 manager shells out to `helm dependency update` when it
# walks chart trees (e.g. the vendored zammad subcharts in configs); the base
# image has no helm binary and the spawn ENOENT crashes the whole run. Pin
# helm 3.x: renovate targets the helm 3 CLI, not helm 4.
ARG HELM_VERSION=v3.22.2
ARG HELM_SHA256=ceb5ab7ba9f8e973a79c23fe68b5932dbf4f943cb2de0679aaf54e68794a9ffd
RUN wget -q -O /tmp/helm.tgz "https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz" \
 && echo "${HELM_SHA256}  /tmp/helm.tgz" | sha256sum -c - \
 && tar -xzf /tmp/helm.tgz -C /tmp \
 && install /tmp/linux-amd64/helm /usr/local/bin/helm \
 && rm -rf /tmp/helm.tgz /tmp/linux-amd64

# Private Go modules are fetched with a token: insteadOf rewrites the SSH
# form of github.com URLs to HTTPS, and callers (Drone CI, the worker
# entrypoint wrapper) materialize a ~/.netrc from the token secret.
# --system so the rewrite is visible to every UID, incl. the runtime user.
RUN git config --system url."https://github.com/".insteadOf "git@github.com:"

# The runtime user needs a writable HOME: go build cache, module cache and
# the materialized ~/.netrc all live under it. The pod spec pins
# runAsUser: 1000 (containerbase's default uid), which overrides any image
# USER, so the writable dirs are owned by 1000.
RUN mkdir -p /home/renovate/.cache/go-build /home/renovate/go \
 && chown -R 1000:1000 /home/renovate

# Some child processes (e.g. go spawned by make in a post-upgrade task) lose
# the HOME env var and fall back to the passwd home (/home/ubuntu in the
# base image). Keep that fallback path writable too so GOCACHE and
# GOMODCACHE resolve to a working directory in every case.
RUN chown -R 1000:1000 /home/ubuntu \
 && mkdir -p /home/ubuntu/.cache/go-build /home/ubuntu/go \
 && chown 1000:1000 /home/ubuntu/.cache /home/ubuntu/go

# /home/ubuntu/go is a containerbase symlink into /tmp/containerbase/cache/go,
# and Renovate strips GOPATH/GOMODCACHE/GOCACHE from spawned commands and pins
# HOME=/home/ubuntu for them. The cache root ships root-owned, so materialize
# the target and hand the whole tree to the runtime user; otherwise go fails
# with "could not create module cache: mkdir /home/ubuntu/go/pkg/mod".
RUN mkdir -p /tmp/containerbase/cache/go \
 && chown -R 1000:1000 /tmp/containerbase

USER 1000

ENV PATH="/usr/local/go/bin:${PATH}"
ENV HOME=/home/renovate
