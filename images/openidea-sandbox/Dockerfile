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
# PLATFORMS=linux/amd64,linux/arm64
FROM debian:trixie-slim@sha256:a72b4433de1cf7d6bae0c4cee74d0547f58601a643b3375f070c51600d63b6b2
ARG VERSION=2
ARG TARGETARCH
# renovate: datasource=github-releases depName=kubernetes/kubernetes
ARG KUBECTL_VERSION=v1.37.3
# renovate: datasource=github-releases depName=argoproj/argo-cd
ARG ARGOCD_VERSION=v3.6.4
# renovate: datasource=github-releases depName=neovim/neovim
ARG NVIM_VERSION=v0.12.5
# renovate: datasource=github-releases depName=coder/code-server
ARG CODE_SERVER_VERSION=v4.146.0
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
COPY --chmod=755 entrypoint.sh /usr/local/bin/entrypoint.sh
USER 1000:1000
WORKDIR /home/dev
EXPOSE 2222
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
