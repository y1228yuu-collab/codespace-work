FROM debian:trixie-slim

ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
    bash \
    ca-certificates \
    curl \
    git \
    openssh-client \
    openssh-server \
    sudo \
    procps \
    iproute2 \
    util-linux \
    tzdata \
    qemu-system-x86 \
    qemu-utils \
    unzip \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspaces/codespace-work

CMD ["/bin/bash"]
