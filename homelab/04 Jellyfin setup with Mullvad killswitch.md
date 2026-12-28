# Running Jellyfin over Tailscale with a Mullvad Kill Switch (media stack part 1)

## Summary

An old Debian laptop now runs Jellyfin in Docker. The web interface is published only on the laptop's Tailscale address, and Jellyfin's outbound traffic goes through Mullvad (WireGuard) using gluetun. The kill switch was tested by deleting the tunnel interface. This document covers the setup, the problems hit along the way, and what still needs verification.

## Environment

| Component | Details |
|---|---|
| Host | Old laptop, Debian |
| Remote access | Tailscale |
| Containers | gluetun, Jellyfin (Docker Compose) |
| VPN | Mullvad, WireGuard |
| Admin client | Mac, over SSH |

## Goal

Reach Jellyfin only through my tailnet, and make sure Jellyfin cannot reach the internet outside the VPN. I also want to be able to reproduce the environment and understand each layer.

## Design Decisions

**VPN in a container, not on the host.** Tailscale and a host VPN client would both want control of routing and DNS. Jellyfin uses gluetun's network (`network_mode: "service:gluetun"`), so the VPN and kill switch apply to Jellyfin only. SSH and Tailscale on the host are unaffected.

**Port bound to one address.** Port 8096 is published on the Tailscale IP only. Docker bypasses firewalls such as ufw, so a plain `8096:8096` would have exposed it to the local network.

## Implementation

### 1. Fix the DNS conflict

After re-authenticating Tailscale, its health check reported that `/etc/resolv.conf` had been overwritten. `dhcpcd` and Tailscale were both writing to it. Adding `systemd-resolved` gives both a single place to register DNS servers.

```bash
sudo apt install systemd-resolved
sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
sudo reboot
```

### 2. Allow binding to the Tailscale address early

This lets services bind to the Tailscale IP even if Tailscale is not up yet.

```bash
echo 'net.ipv4.ip_nonlocal_bind=1' | sudo tee /etc/sysctl.d/99-tailscale-bind.conf
sudo sysctl --system
```

### 3. Secrets

`~/jellyfin/.env`, mode `600`, never committed:

```
WG_KEY=<WireGuard private key>
WG_ADDRESS=<IPv4 tunnel address>/32
TS_IP=<Tailscale IPv4>
```

### 4. Compose file

`~/jellyfin/compose.yaml`:

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun:v3
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    environment:
      - VPN_SERVICE_PROVIDER=mullvad
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=${WG_KEY}
      - WIREGUARD_ADDRESSES=${WG_ADDRESS}
      - SERVER_COUNTRIES=Canada # any Mullvad country
    ports:
      - "${TS_IP}:8096:8096"
    volumes:
      - ./gluetun:/gluetun
    restart: unless-stopped

  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    user: "1000:1000"
    network_mode: "service:gluetun"
    depends_on:
      gluetun:
        condition: service_healthy
    volumes:
      - ./config:/config
      - ./cache:/cache
      - ${HOME}/media:/media:ro
    restart: unless-stopped
```

```bash
mkdir -p ~/media/movies ~/media/shows
sudo docker compose up -d
```

## Verification

Compare the host's public IP with the container's. They should differ, and did:

```bash
curl -4 https://am.i.mullvad.net/ip
sudo docker exec jellyfin curl -s https://am.i.mullvad.net/ip
```

Test the kill switch by removing the tunnel, then immediately making a request. The request timed out, as intended:

```bash
sudo docker exec gluetun ip link del tun0
sudo docker exec jellyfin curl -m 5 https://am.i.mullvad.net/ip
```

gluetun's DNS server listens on `[::]:53` inside its own network namespace. On the host, port 53 showed only `127.0.0.53` and `127.0.0.54`, which belong to `systemd-resolved`.

## Problems Encountered

**SSH refused after re-adding the laptop to the tailnet.** `sshd` had a `ListenAddress` pinned to a different IP than the laptop's current Tailscale one. Updating it and restarting SSH was the fix.

**`.env` missing from the project folder.** It had been created at `/.env` instead of `~/jellyfin/.env`. Moving it and correcting ownership fixed it.

**"Operation not permitted" in gluetun logs.** The likely cause is the firewall blocking DNS lookups while the tunnel was deleted.

## Still to Verify or Do

- Confirm the tunnel recovers after the kill switch test.
- Confirm port 8096 is listening only on the Tailscale address.
- Reboot and check SSH, both containers and the web page.
- Confirm the Jellyfin login works and a test video plays.
- Disable Tailscale key expiry for the laptop.
- Confirm lid-close and sleep are disabled.
- Set up SSH keys and back up `~/jellyfin`.

## Takeaways

When two programs manage the same file or setting, find out who owns it before applying workarounds. Binding to a Tailscale address limits exposure, but the address can change if the machine is removed and added again. A kill switch is only proven by breaking the tunnel on purpose.