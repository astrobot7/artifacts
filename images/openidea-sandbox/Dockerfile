# Sandboxed SSH host for OpenIDEA remote development (github.com/l0ng-ai/openidea). The desktop
# app SSHes in, uploads openidea-server to ~/.openidea/server/ and runs it as `--stdio`; this image
# only provides sshd and a dev userland. Everything runs as uid 1000 (`dev`, home /home/dev): sshd
# listens on 2222 unprivileged, so the pod needs no root and no capabilities, and the root
# filesystem can be read-only. sshd_config and authorized_keys are mounted at /etc/openidea/.
# The ed25519 host key is created on first start in ~/.ssh-host (keep $HOME on a volume).
# Cloud tools (gcloud + GKE auth plugin, kubectl, argocd) keep their config and logins in $HOME.
# Editor: Neovim plus what LSP installers (Mason) and pickers need: node/npm, Go, ripgrep, fd;
# zsh and fzf for a dotfiles shell. code-server: VS Code in the browser, run as its own container
# from this image so its terminal has the same tools.
# iOS: the Swift toolchain (swift.org, in /opt/swift) and xtool (github.com/xtool-org/xtool), which
# builds, signs and installs iOS apps from SwiftPM packages. `xtool setup` (Apple login, and the
# iOS SDK made from an Xcode.xip) writes only to $HOME: ~/.swiftpm/swift-sdks and ~/.cache/xtool.
# xtool ships as an AppImage; it is unpacked here because the pod has no FUSE.
# Rex (superlogical.com/rex) from its apt repo, for `rex -S ssh://dev@dev.aswinkm.dev:32224`: Rex
# starts a personal server over SSH on demand, so the pod needs no systemd.
# PLATFORMS=linux/amd64
FROM debian:trixie-slim@sha256:a72b4433de1cf7d6bae0c4cee74d0547f58601a643b3375f070c51600d63b6b2
ARG VERSION=4
ARG TARGETARCH
# renovate: datasource=github-releases depName=kubernetes/kubernetes
ARG KUBECTL_VERSION=v1.37.3
# renovate: datasource=github-releases depName=argoproj/argo-cd
ARG ARGOCD_VERSION=v3.6.4
# renovate: datasource=github-releases depName=neovim/neovim
ARG NVIM_VERSION=v0.12.5
# renovate: datasource=github-releases depName=coder/code-server
ARG CODE_SERVER_VERSION=v4.146.0
# renovate: datasource=github-tags depName=swiftlang/swift
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
ARG SWIFT_PLATFORM=debian13
# Swift 6.x release signing key (as in github.com/swiftlang/swift-docker), from keyserver.ubuntu.com.
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# renovate: datasource=github-releases depName=xtool-org/xtool
ARG XTOOL_VERSION=1.24.0
ENV LANG=C.UTF-8
RUN set -eu; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      openssh-server openssh-sftp-server ca-certificates curl git gzip findutils procps less \
      vim-tiny unzip xz-utils make build-essential tmux gnupg \
      zsh fzf ripgrep fd-find jq nodejs npm golang-go python3; \
    curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg; \
    echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" \
      > /etc/apt/sources.list.d/google-cloud-sdk.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends google-cloud-cli google-cloud-cli-gke-gcloud-auth-plugin; \
    curl -fsSL -o /usr/share/keyrings/rex-archive-keyring.gpg https://pkgs.superlogical.com/rex/keys/rex-archive-keyring.gpg; \
    echo "deb [signed-by=/usr/share/keyrings/rex-archive-keyring.gpg] https://pkgs.superlogical.com/rex/apt stable main" \
      > /etc/apt/sources.list.d/rex.list; \
    printf 'Package: rex\nPin: origin pkgs.superlogical.com\nPin-Priority: 1001\n' > /etc/apt/preferences.d/rex; \
    apt-get update; \
    apt-cache madison rex | grep -q pkgs.superlogical.com; \
    apt-get install -y --no-install-recommends rex; \
    rex version; \
    rm -rf /var/lib/apt/lists/* /etc/ssh/ssh_host_*; \
    cd /tmp; \
    curl -fsSLO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl"; \
    echo "$(curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl.sha256")  kubectl" | sha256sum -c -; \
    curl -fsSLO "https://github.com/argoproj/argo-cd/releases/download/${ARGOCD_VERSION}/argocd-linux-${TARGETARCH}"; \
    curl -fsSL "https://github.com/argoproj/argo-cd/releases/download/${ARGOCD_VERSION}/cli_checksums.txt" \
      | grep " argocd-linux-${TARGETARCH}\$" | sha256sum -c -; \
    case "$TARGETARCH" in amd64) nvim=nvim-linux-x86_64 ;; arm64) nvim=nvim-linux-arm64 ;; esac; \
    curl -fsSLO "https://github.com/neovim/neovim/releases/download/${NVIM_VERSION}/${nvim}.tar.gz"; \
    curl -fsSL "https://api.github.com/repos/neovim/neovim/releases/tags/${NVIM_VERSION}" \
      | jq -r --arg n "${nvim}.tar.gz" '.assets[] | select(.name == $n) | "\(.digest | ltrimstr("sha256:"))  \(.name)"' \
      | sha256sum -c -; \
    tar -xzf "${nvim}.tar.gz" -C /opt; \
    ln -s "/opt/${nvim}/bin/nvim" /usr/local/bin/nvim; \
    rm -f "${nvim}.tar.gz"; \
    cs="code-server_${CODE_SERVER_VERSION#v}_${TARGETARCH}.deb"; \
    curl -fsSLO "https://github.com/coder/code-server/releases/download/${CODE_SERVER_VERSION}/${cs}"; \
    curl -fsSL "https://api.github.com/repos/coder/code-server/releases/tags/${CODE_SERVER_VERSION}" \
      | jq -r --arg n "$cs" '.assets[] | select(.name == $n) | "\(.digest | ltrimstr("sha256:"))  \(.name)"' \
      | sha256sum -c -; \
    dpkg -i "$cs"; \
    rm -f "$cs"; \
    install -m 755 kubectl /usr/local/bin/kubectl; \
    install -m 755 "argocd-linux-${TARGETARCH}" /usr/local/bin/argocd; \
    rm -f kubectl "argocd-linux-${TARGETARCH}"; \
    groupadd -g 1000 dev; \
    useradd -u 1000 -g 1000 -m -d /home/dev -s /bin/bash dev; \
    mkdir -p /run/sshd /etc/openidea
# iOS toolchain: Swift (signature checked against the release key) and xtool (GitHub's asset digest).
RUN set -eu; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      binutils-gold gcc libc6-dev libcurl4-openssl-dev libedit-dev libicu-dev libncurses-dev \
      libpython3-dev libsqlite3-dev libstdc++-14-dev libxml2-dev pkg-config tzdata uuid-dev \
      zlib1g-dev; \
    rm -rf /var/lib/apt/lists/*; \
    cd /tmp; \
    branch=$(printf '%s' "${SWIFT_VERSION}" | tr '[:upper:]' '[:lower:]'); \
    plat=$(printf '%s' "${SWIFT_PLATFORM}" | tr -d .); \
    case "$TARGETARCH" in amd64) sarch="" ;; arm64) sarch="-aarch64" ;; esac; \
    base="https://download.swift.org/${branch}/${plat}${sarch}/${SWIFT_VERSION}/${SWIFT_VERSION}-${SWIFT_PLATFORM}${sarch}"; \
    curl -fsSL -o swift.tar.gz "${base}.tar.gz"; \
    curl -fsSL -o swift.tar.gz.sig "${base}.tar.gz.sig"; \
    export GNUPGHOME="$(mktemp -d)"; \
    gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "${SWIFT_SIGNING_KEY}"; \
    gpg --batch --verify swift.tar.gz.sig swift.tar.gz; \
    mkdir -p /opt/swift; \
    tar -xzf swift.tar.gz -C /opt/swift --strip-components=1; \
    chmod -R o+rX /opt/swift; \
    rm -rf "$GNUPGHOME" swift.tar.gz swift.tar.gz.sig; \
    for f in /opt/swift/usr/bin/*; do ln -s "$f" /usr/local/bin/; done; \
    case "$TARGETARCH" in amd64) xarch=x86_64 ;; arm64) xarch=aarch64 ;; esac; \
    xt="xtool-${xarch}.AppImage"; \
    curl -fsSLO "https://github.com/xtool-org/xtool/releases/download/${XTOOL_VERSION}/${xt}"; \
    curl -fsSL "https://api.github.com/repos/xtool-org/xtool/releases/tags/${XTOOL_VERSION}" \
      | jq -r --arg n "$xt" '.assets[] | select(.name == $n) | "\(.digest | ltrimstr("sha256:"))  \(.name)"' \
      | sha256sum -c -; \
    chmod +x "$xt"; \
    "./$xt" --appimage-extract >/dev/null; \
    mv squashfs-root /opt/xtool; \
    chmod -R a+rX /opt/xtool; \
    rm -f "$xt"; \
    printf '#!/bin/sh\nexec /opt/xtool/AppRun "$@"\n' > /usr/local/bin/xtool; \
    chmod 755 /usr/local/bin/xtool; \
    swift --version; \
    setpriv --reuid=1000 --regid=1000 --clear-groups xtool --help >/dev/null  # as the pod user: --appimage-extract leaves the tree 0700 root
COPY --chmod=755 entrypoint.sh /usr/local/bin/entrypoint.sh
USER 1000:1000
WORKDIR /home/dev
EXPOSE 2222
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
