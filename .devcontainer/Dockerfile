# Ubuntu 26.04 LTS is the oldest Ubuntu release that BUILD.md supports for native
# builds (GLib 2.88, GTK 4.22, libadwaita 1.9).
FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive

# Build dependencies from BUILD.md, plus what is needed to run the app and to
# work in the container. openssh-client lets git use SSH remotes; VS Code
# forwards the host's SSH agent, so no keys are stored in the image.
RUN apt-get update && apt-get dist-upgrade -y && apt-get install -y --no-install-recommends \
        blueprint-compiler \
        build-essential \
        ca-certificates \
        cmake \
        curl \
        git \
        gettext \
        meson \
        openssh-client \
        patch \
        pkg-config \
        python3 \
        libadwaita-1-dev \
        libudev-dev \
        libdrm-dev \
        libgbm-dev \
        libgl1-mesa-dri \
        libxml2-utils \
        desktop-file-utils \
        sudo \
    && rm -rf /var/lib/apt/lists/*

# Use the "ubuntu" uid=1000 user as the dev user, creating it if the base image
# does not ship it.
ARG USERNAME=ubuntu
RUN id -u $USERNAME >/dev/null 2>&1 || useradd --create-home --uid 1000 --shell /bin/bash $USERNAME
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
