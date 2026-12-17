# https://developers.home-assistant.io/docs/apps/configuration#app-dockerfile
ARG BUILD_FROM=ghcr.io/home-assistant/base:3.23
FROM ${BUILD_FROM}

# wg for the tunnel itself, iproute2 for "ip link add ... type wireguard"
# (the kernel module is part of HAOS, so nothing else is needed)
RUN apk add --no-cache iproute2 wireguard-tools-wg

COPY rootfs /

LABEL \
    org.opencontainers.image.title="Home Assistant App: WireGuard Client" \
    org.opencontainers.image.description="Minimal WireGuard client for Home Assistant." \
    org.opencontainers.image.source="https://github.com/tjakubo/ha-wireguard-client" \
    org.opencontainers.image.licenses="MIT"
