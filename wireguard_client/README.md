# Home Assistant App: WireGuard Client

WireGuard: fast, modern, secure VPN tunnel. This app makes Home Assistant a
client of one.

## About

[WireGuard®][wireguard] is an extremely simple yet fast and modern VPN that
utilizes state-of-the-art cryptography. It aims to be faster, simpler, leaner,
and more useful than IPsec, while avoiding the massive headache.

## This app is a WireGuard client, not a server

This app has Home Assistant join an existing WireGuard network as a
**client**: it connects **to** one peer, for example a server on a VPS or on
your router, and routes only the networks you list through it. Everything
else keeps using your normal network.

It is deliberately minimal: no DNS changes, no firewall or NAT rules, no
default route, no web UI or API. Full tunnel (`0.0.0.0/0`) is not supported.

If you want your devices to connect **to** Home Assistant instead, use the
WireGuard server app from the Home Assistant Community Apps.

"WireGuard" and the "WireGuard" logo are registered trademarks of
Jason A. Donenfeld, used here in accordance with the
[WireGuard trademark policy](https://www.wireguard.com/trademark-policy/).
This app is not affiliated with the WireGuard project.

[wireguard]: https://www.wireguard.com
