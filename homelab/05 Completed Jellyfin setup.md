# Media stack notes, part 2

This picks up after the first stage (04): Debian laptop, Tailscale, systemd-resolved, and Jellyfin behind gluetun on a vpn.

## What runs now

Everything is defined in `~/jellyfin/compose.yaml`. The old two-container version is `compose.yaml.bak`. Gluetun holds the VPN tunnel and kill switch and publishes the web pages only on the Tailscale IP. The other six containers share its network and reach each other at `localhost`.

| App | Job |
|---|---|
| Jellyfin | Plays the library |
| qBittorrent | Downloads |
| Prowlarr | Manages indexers |
| Sonarr | TV |
| Radarr | Movies |
| Seerr | Request page |

Media is in `~/media/{downloads,movies,shows}`. qBittorrent, Sonarr and Radarr see it as `/data`; Jellyfin sees it as `/media`, read-only.

## What we configured

In qBittorrent, intended settings: save path `/data/downloads`, network interface `tun0`, and excluded file names `*.exe *.scr *.lnk *.bat *.cmd *.msi *.vbs *.js *.ps1 *.jar *.zipx *.arj`, one per line.

Radarr and Sonarr use root folders `/data/movies` and `/data/shows`, with qBittorrent at `localhost:port`. Allowed Hosts is the Tailscale IP plus `localhost`, with Authentication Required set to Enabled.

Prowlarr has Internet Archive as its indexer (), synced to the apps through Settings, Apps, using `localhost` URLs and each app's API key. Seerr connects to Jellyfin, Radarr and Sonarr on `localhost`.

Sintel was downloaded, imported by hand (Radarr couldn't parse the filename) and played. Automated downloads work, and the stack survived a reboot.

## Everyday commands

```bash
cd ~/jellyfin
sudo docker compose ps
sudo docker compose logs --tail 40 NAME
sudo docker exec qbittorrent curl -s https://am.i.mullvad.net/connected
find ~/media -type f -links +1 -exec ls -li {} +   # hardlinks
df -h ~
```

Update (ensure backup is made first):

```bash
sudo apt update && sudo apt upgrade
sudo docker compose pull && sudo docker compose up -d
```

Back up, with containers stopped. The archive holds the VPN key, so keep it private and copy it off the laptop. It does not include videos.

```bash
cd ~
sudo docker compose -f jellyfin/compose.yaml stop
sudo tar czf jellyfin-backup.tar.gz jellyfin
sudo docker compose -f jellyfin/compose.yaml start
```

## Rebuilding elsewhere

Do the host steps first: Tailscale, DNS fix, SSH, Docker, sleep and lid settings, and `net.ipv4.ip_nonlocal_bind=1`. Then create the folders, add a `.env` with `WG_KEY`, `WG_ADDRESS` and `TS_IP` (`chmod 600`), and use this compose file. Change the user paths and IDs if they differ.

```yaml
x-arr: &arr
  network_mode: "service:gluetun"
  depends_on:
    gluetun:
      condition: service_healthy
  restart: unless-stopped

x-env: &env
  PUID: ${PUID}
  PGID: ${PGID}
  TZ: ${TZ}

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
      - SERVER_COUNTRIES=${VPN_COUNTRY}
    ports:
      - "${TS_IP}:8096:8096"
      - "${TS_IP}:8080:8080"
      - "${TS_IP}:9696:9696"
      - "${TS_IP}:8989:8989"
      - "${TS_IP}:7878:7878"
      - "${TS_IP}:5055:5055"
    volumes:
      - ./gluetun:/gluetun
    restart: unless-stopped

  jellyfin:
    <<: *arr
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    user: "${PUID}:${PGID}"
    volumes:
      - ./config:/config
      - ./cache:/cache
      - ${MEDIA_DIR}:/media:ro

  qbittorrent:
    <<: *arr
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    environment:
      <<: *env
      WEBUI_PORT: 8080
    volumes:
      - ./qbittorrent:/config
      - ${MEDIA_DIR}:/data

  prowlarr:
    <<: *arr
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment: *env
    volumes:
      - ./prowlarr:/config

  sonarr:
    <<: *arr
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment: *env
    volumes:
      - ./sonarr:/config
      - ${MEDIA_DIR}:/data

  radarr:
    <<: *arr
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment: *env
    volumes:
      - ./radarr:/config
      - ${MEDIA_DIR}:/data

  seerr:
    <<: *arr
    image: ghcr.io/seerr-team/seerr:latest
    container_name: seerr
    init: true
    volumes:
      - ./seerr:/app/config
```