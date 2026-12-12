# ws-scrcpy (github.com/NetrisTV/ws-scrcpy): scrcpy in the browser. Streams an Android device's screen as
# H.264 over adb and decodes it in the browser, with touch, keyboard, clipboard, adb shell and file push.
# Runs next to the homelab's Android emulator on vault and uses its adb server (localhost:5037 in the
# same pod); pick "proxy over adb" in the UI so the stream goes through this server. No auth of its own:
# keep it behind a login. Built from a pinned master commit (the last release, v0.8.1, is from 2024).
# Listens on 8000 as uid 1000.
# PLATFORMS=linux/amd64
ARG VERSION=cd6cea6ebde17af6685c2b325183fc24bef9d52b

FROM node:22-bookworm@sha256:a9d1a8d55c021ed343f07bf360b214da01a663c00e1ea1ab925e64b296611a31 AS build
ARG VERSION
WORKDIR /src
RUN set -eu; \
    git init -q .; \
    git fetch -q --depth 1 https://github.com/NetrisTV/ws-scrcpy.git "$VERSION"; \
    git checkout -q FETCH_HEAD; \
    # appium is optional and only drives iOS devices
    npm ci --omit=optional; \
    npm run dist; \
    cd dist; \
    npm install --omit=dev --omit=optional

FROM node:22-bookworm-slim@sha256:bb1bfa8eeb0ecbb463fc52f1b689d147b73f53cc57ab6cf0d22eb27504e27070
RUN set -eu; \
    apt-get update; \
    apt-get install -y --no-install-recommends adb; \
    rm -rf /var/lib/apt/lists/*
COPY --from=build /src/dist /app
WORKDIR /app
USER 1000:1000
ENV HOME=/tmp
EXPOSE 8000
CMD ["node", "index.js"]
