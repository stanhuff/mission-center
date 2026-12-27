# Mirrors the build environment from .gitlab-ci.yml, pinned to Ubuntu 24.04 LTS
# ("noble") — the CI's 24.10 is EOL and its apt repos are gone. 24.04 is the
# release the README's dependency instructions target.
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# Build + runtime dependencies for the GTK4 / libadwaita app, Meson, and the
# blueprint-compiler subproject. libgl1-mesa-dev is required because build.rs
# links against -lGL for the OpenGL graph rendering.
RUN apt-get update && apt-get dist-upgrade -y && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        git \
        gettext \
        pkg-config \
        python3 \
        python3-pip \
        python3-gi \
        libadwaita-1-dev \
        libdbus-1-dev \
        libudev-dev \
        libdrm-dev \
        libgbm-dev \
        libgl1-mesa-dev \
        libgl1-mesa-dri \
        desktop-file-utils \
        sudo \
    && rm -rf /var/lib/apt/lists/*

# Meson and Ninja from pip to match CI (newer than the apt versions).
RUN pip install --break-system-packages meson ninja

# The CI symlinks `python` -> `python3` because meson scripts expect `python`.
RUN ln -sf /usr/bin/python3 /usr/local/bin/python

# Ubuntu 24.10 ships a default "ubuntu" uid=1000 user; reuse it as the dev user.
ARG USERNAME=ubuntu
RUN echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

USER $USERNAME
ENV HOME=/home/$USERNAME

# Install the Rust toolchain via rustup for the dev user (as CI does).
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --no-modify-path
RUN $HOME/.cargo/bin/rustup component add rustfmt clippy

# Claude Code CLI (official native installer, installs to ~/.local/bin).
RUN curl -fsSL https://claude.ai/install.sh | bash

# ~/.local/bin for claude, ~/.cargo/bin for the Rust toolchain.
ENV PATH=$HOME/.local/bin:$HOME/.cargo/bin:$PATH

ENV DEBIAN_FRONTEND=
