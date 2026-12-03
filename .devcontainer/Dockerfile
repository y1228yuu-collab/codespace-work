FROM alpine:3.24.2

RUN apk add --no-cache \
    bash \
    ca-certificates \
    curl \
    git \
    openssh-client \
    openssh-server \
    sudo \
    shadow \
    libstdc++ \
    libgcc \
    tzdata \
    qemu-system-x86 \
    qemu-img \
    && ssh-keygen -A

ENV LANG=C.UTF-8

WORKDIR /workspaces/codespace-work

CMD ["/bin/bash"]
