# Build context is lab/Cogentive_Student_Installers (see devcontainer.json),
# so the course key file is never sent to the builder.
FROM mcr.microsoft.com/devcontainers/base:ubuntu26.04

# Set by BuildKit: arm64 on Apple silicon, amd64 on Intel/AMD.
ARG TARGETARCH

COPY SHA256SUMS cogentive-cordis_*_${TARGETARCH}.deb /tmp/cordis/
RUN cd /tmp/cordis \
 && sha256sum --check --ignore-missing SHA256SUMS \
 && apt-get update \
 && apt-get install -y --no-install-recommends ./cogentive-cordis_*.deb python3 python3-pip python3-venv \
 && rm -rf /tmp/cordis /var/lib/apt/lists/*

# uv and uvx, from the official Astral image.
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

# Pre-create the state folders so the named volumes mounted here are writable by vscode.
RUN install -d -o vscode -g vscode /home/vscode/.cordis-course \
 && install -d -m 700 -o vscode -g vscode /home/vscode/.claude
