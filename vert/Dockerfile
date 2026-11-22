# syntax=docker/dockerfile:1

# Wrapper around the upstream Vert image (ghcr.io/vert-sh/vert). Upstream only
# publishes `latest`, `main` and `sha-*` tags — never a version — while the
# Home Assistant Supervisor pulls exactly `<image>:<addon version>`.
#
# This wrapper pins a digest (kept up to date by .github/workflows/
# update-upstream.yml) and is rebuilt/pushed by .github/workflows/
# docker-publish.yml as jonthekiller/vert-addon-{amd64,aarch64}:<version>.
#
# The base index is multi-arch (amd64/arm64): buildx resolves the matching
# platform layer for each build.

ARG VERT_DIGEST=sha256:67cc0ecfcc81ea6c0c7dd730582acc1093cd2e97a96f365fa5b69d7bc0edbd8b
FROM ghcr.io/vert-sh/vert@${VERT_DIGEST}
