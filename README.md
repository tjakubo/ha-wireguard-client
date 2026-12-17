# Home Assistant App: WireGuard Client

WireGuard: fast, modern, secure VPN tunnel. This app makes Home Assistant a
client of one.

## About

[WireGuard®][wireguard] is an extremely simple yet fast and modern VPN that
utilizes state-of-the-art cryptography. It aims to be faster, simpler, leaner,
and more useful than IPsec, while avoiding the massive headache.

It intends to be considerably more performant than OpenVPN. WireGuard is
designed as a general-purpose VPN for running on embedded interfaces and
supercomputers alike, fit for many different circumstances.

Initially released for the Linux kernel, it is now cross-platform (Windows,
macOS, BSD, iOS, Android) and widely deployable, including on Home Assistant
via this app.

[:books: Read the full app documentation][docs]

## This app is a WireGuard client, not a server

This app has Home Assistant join an existing WireGuard network as a
**client**: it connects **to** one peer, for example a server on a VPS or on
your router, and routes only the networks you list through it. Everything
else keeps using your normal network.

It is deliberately minimal: no `wg-quick`, so no DNS changes, no firewall or
NAT rules and no default route, and no web UI or API. Full tunnel
(`0.0.0.0/0`) is not supported.

The other direction is not what this app does. If you want your phone, laptop
and other devices to connect **to** Home Assistant, use the
[WireGuard server app][wireguard-server] instead.

## Installation

Add the app repository `https://github.com/tjakubo/ha-addons` in Home
Assistant (Settings > Apps > App store > ⋮ > Repositories), not this one.
This repository is the app's source; it builds and publishes the image
`ghcr.io/tjakubo/ha-wireguard-client`.

## Releasing

1. Change the app, bump `version` in `wireguard_client/config.yaml` and add a
   `CHANGELOG.md` entry.
2. Push to `main`: the Builder workflow builds `aarch64` and `amd64` images
   and publishes them to GHCR with tags `<version>` and `latest`.
3. Copy the app's metadata into `ha-addons` with its `sync.sh` and push
   there. Home Assistant then offers the update.

The GHCR package must be public (first release only: package settings on
GitHub), otherwise Home Assistant cannot pull it.

## License

[MIT License](LICENSE.md).

"WireGuard" and the "WireGuard" logo are registered trademarks of
Jason A. Donenfeld, used here in accordance with the
[WireGuard trademark policy](https://www.wireguard.com/trademark-policy/).
This app is not affiliated with the WireGuard project.

[docs]: https://github.com/tjakubo/ha-wireguard-client/blob/main/wireguard_client/DOCS.md
[wireguard-server]: https://github.com/hassio-addons/app-wireguard
[wireguard]: https://www.wireguard.com
