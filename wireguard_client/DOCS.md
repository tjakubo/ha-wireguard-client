# Home Assistant App: WireGuard Client

Connects Home Assistant to one WireGuard peer (a server) as a client, and
routes only the networks you list through it. Everything else keeps using
your normal network.

It does exactly that and nothing more:

- no `wg-quick`: no DNS changes, no firewall/NAT rules, no default route
- no web UI or API
- the interface is called `wgclient0`, so it never clashes with a `wg0`
  from another app (e.g. the WireGuard server app)

## Configuration

```yaml
private_key: "<this client's private key>"
address: 10.0.16.123/32
peer_public_key: "<server public key>"
peer_endpoint: vpn.example.com:51820
allowed_ips:
  - 10.0.16.0/24
persistent_keepalive: 25
mtu: 1420
```

| Option | Required | Description |
| --- | --- | --- |
| `private_key` | yes | This client's private key (`wg genkey`). |
| `address` | yes | Tunnel address with prefix, e.g. `10.0.16.123/32`. |
| `peer_public_key` | yes | The server's public key. |
| `peer_preshared_key` | no | Preshared key, if the server uses one. |
| `peer_endpoint` | yes | Server `host:port`. A hostname is re-resolved while the tunnel is down. |
| `allowed_ips` | yes | Networks reached through the tunnel, written as network addresses (`10.0.16.0/24`, not `10.0.16.123/24`). Routed into the tunnel and the only sources accepted from it. `0.0.0.0/0` and `::/0` are refused. |
| `persistent_keepalive` | no | Seconds between keepalives (default 25). Keep it on if the server side must reach Home Assistant, otherwise your router's NAT forgets the tunnel. |
| `mtu` | no | Interface MTU (default 1420). |
| `listen_port` | no | Fixed local UDP port. Random if not set. |

On the server, the peer entry for Home Assistant needs
`AllowedIPs = <your address>/32` (e.g. `10.0.16.123/32`).

## What can use the tunnel

The interface lives in the host network, so Home Assistant Core (and other
host-network apps) can use it directly: outgoing connections to the listed
networks leave from the tunnel address, and hosts on those networks can
reach Home Assistant on that address (e.g. `http://10.0.16.123:8123`).

Apps on the internal Docker network are on purpose not NATed into the
tunnel: their packets have a `172.30.x.x` source, which the server drops.

## Status

The log shows when the tunnel comes up and when the handshake with the peer
is gained or lost (checked every 30 seconds).
