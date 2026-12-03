FROM alpine:3.24.2

RUN apk add --no-cache \
    bash \
    ca-certificates \
    curl \
    git \
    openssh-client \
    sudo \
    shadow \
    libstdc++ \
    libgcc \
    tzdata

ENV LANG=C.UTF-8

WORKDIR /workspaces/codespace-work

CMD ["/bin/bash"]
