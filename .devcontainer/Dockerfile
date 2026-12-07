# NeonCore Multi-Repo DevContainer
# Based on Microsoft devcontainer image with uv, Claude Code, Node 22, and multi-language tooling
FROM ghcr.io/astral-sh/uv:0.10@sha256:10902f58a1606787602f303954cea099626a4adb02acbac4c69920fe9d278f82 AS uv
FROM mcr.microsoft.com/devcontainers/base:ubuntu24.04@sha256:4bcb1b466771b1ba1ea110e2a27daea2f6093f9527fb75ee59703ec89b5561cb

ARG TZ
ENV TZ="$TZ"

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Install additional system packages (base image already includes git, curl, sudo, etc.)
RUN apt-get update && apt-get install -y --no-install-recommends \
  # Sandboxing support for Claude Code
  bubblewrap \
  socat \
  # Modern CLI tools
  fd-find \
  ripgrep \
  tmux \
  zsh \
  # Build tools
  build-essential \
  cmake \
  ninja-build \
  pkg-config \
  # Utilities
  jq \
  nano \
  shellcheck \
  unzip \
  vim \
  # Network tools (for security testing)
  dnsutils \
  iproute2 \
  ipset \
  iptables \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install git-delta with SHA-256 verification
ARG GIT_DELTA_VERSION=0.18.2
ARG GIT_DELTA_SHA256_AMD64=1658c7b61825d411b50734f34016101309e4b6e7f5799944cf8e4ac542cebd7f
ARG GIT_DELTA_SHA256_ARM64=937781aa7788e1510858743fff6c9a8b4a69fe0a22a7c8a69493e633227939a9
RUN ARCH=$(dpkg --print-architecture) && \
  case "${ARCH}" in \
    amd64) EXPECTED_SHA="${GIT_DELTA_SHA256_AMD64}" ;; \
    arm64) EXPECTED_SHA="${GIT_DELTA_SHA256_ARM64}" ;; \
    *) echo "Unsupported architecture: ${ARCH}" && exit 1 ;; \
  esac && \
  curl -fsSL "https://github.com/dandavison/delta/releases/download/${GIT_DELTA_VERSION}/git-delta_${GIT_DELTA_VERSION}_${ARCH}.deb" -o /tmp/git-delta.deb && \
  echo "${EXPECTED_SHA}  /tmp/git-delta.deb" | sha256sum -c - && \
  dpkg -i /tmp/git-delta.deb && \
  rm -f /tmp/git-delta.deb

# Install uv (Python package manager) via multi-stage copy
COPY --from=uv /uv /usr/local/bin/uv

# Install fzf from GitHub releases with SHA-256 verification
ARG FZF_VERSION=0.70.0
ARG FZF_SHA256_AMD64=8fd0e0b93bdf64ba90081ffb6658d77ea5a024c122b36852b1de30f9d2733754
ARG FZF_SHA256_ARM64=90a07a13b61f56dd59ccfd0f0bf05070e9cec067713d313fa2607aab2dc0e422
RUN ARCH=$(dpkg --print-architecture) && \
  case "${ARCH}" in \
    amd64) FZF_ARCH="linux_amd64"; EXPECTED_SHA="${FZF_SHA256_AMD64}" ;; \
    arm64) FZF_ARCH="linux_arm64"; EXPECTED_SHA="${FZF_SHA256_ARM64}" ;; \
    *) echo "Unsupported architecture: ${ARCH}" && exit 1 ;; \
  esac && \
  curl -fsSL "https://github.com/junegunn/fzf/releases/download/v${FZF_VERSION}/fzf-${FZF_VERSION}-${FZF_ARCH}.tar.gz" -o /tmp/fzf.tar.gz && \
  echo "${EXPECTED_SHA}  /tmp/fzf.tar.gz" | sha256sum -c - && \
  tar -xzf /tmp/fzf.tar.gz -C /usr/local/bin && \
  rm -f /tmp/fzf.tar.gz

# Create directories and set ownership (combined for fewer layers)
RUN mkdir -p /commandhistory /workspace /home/vscode/.claude /opt && \
  touch /commandhistory/.bash_history && \
  touch /commandhistory/.zsh_history && \
  chown -R vscode:vscode /commandhistory /workspace /home/vscode/.claude /opt

# Set environment variables
ENV DEVCONTAINER=true
ENV SHELL=/bin/zsh
ENV EDITOR=nano
ENV VISUAL=nano

WORKDIR /workspace

# Switch to non-root user for remaining setup
USER vscode

# Set PATH early so claude and other user-installed binaries are available
ENV PATH="/home/vscode/.local/bin:$PATH"

# Install Python 3.13 via uv (fast binary download, not source compilation)
RUN uv python install 3.13 --default

# Install ast-grep and ruff via uv tool
RUN uv tool install ast-grep-cli && \
  uv tool install ruff

# Install fnm (Fast Node Manager) from pinned GitHub release with SHA-256 verification and Node 22
ARG FNM_VERSION=1.38.1
ARG FNM_SHA256_AMD64=b69e5c9a05c1e17e4a7de9a17df14ba430d049f2591af791a6f850a170296069
ARG FNM_SHA256_ARM64=69feda9455931c26c84be9f95f5e6f69e8b64686e68069fab7cfc34756cd2944
ARG NODE_VERSION=22
ENV FNM_DIR="/home/vscode/.fnm"
RUN ARCH=$(dpkg --print-architecture) && \
  case "${ARCH}" in \
    amd64) FNM_ASSET="fnm-linux.zip"; EXPECTED_SHA="${FNM_SHA256_AMD64}" ;; \
    arm64) FNM_ASSET="fnm-arm64.zip"; EXPECTED_SHA="${FNM_SHA256_ARM64}" ;; \
    *) echo "Unsupported architecture: ${ARCH}" && exit 1 ;; \
  esac && \
  mkdir -p "$FNM_DIR" && \
  curl -fsSL "https://github.com/Schniz/fnm/releases/download/v${FNM_VERSION}/${FNM_ASSET}" -o /tmp/fnm.zip && \
  echo "${EXPECTED_SHA}  /tmp/fnm.zip" | sha256sum -c - && \
  unzip -qo /tmp/fnm.zip -d "$FNM_DIR" && \
  chmod +x "$FNM_DIR/fnm" && \
  rm -f /tmp/fnm.zip && \
  export PATH="$FNM_DIR:$PATH" && \
  eval "$(fnm env)" && \
  fnm install ${NODE_VERSION} && \
  fnm default ${NODE_VERSION}

# Install Oh My Zsh via SHA-256 verified pinned zsh-in-docker release script
ARG ZSH_IN_DOCKER_VERSION=1.2.1
ARG ZSH_IN_DOCKER_SHA256=0cf15b6f9c63a8103eb33bad87dc4b43fed0e0ad5884dff90f943ee1e868796e
RUN curl -fsSL "https://github.com/deluan/zsh-in-docker/releases/download/v${ZSH_IN_DOCKER_VERSION}/zsh-in-docker.sh" -o /tmp/zsh-in-docker.sh && \
  echo "${ZSH_IN_DOCKER_SHA256}  /tmp/zsh-in-docker.sh" | sha256sum -c - && \
  sh /tmp/zsh-in-docker.sh -p git -x && \
  rm -f /tmp/zsh-in-docker.sh

# Copy zsh configuration
COPY --chown=vscode:vscode .zshrc /home/vscode/.zshrc.custom

# Append custom zshrc to the main one
RUN echo 'source ~/.zshrc.custom' >> /home/vscode/.zshrc

# Copy post_install script
COPY --chown=vscode:vscode post_install.py /opt/post_install.py
