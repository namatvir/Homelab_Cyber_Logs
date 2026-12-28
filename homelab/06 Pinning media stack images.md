# Pinning the Media Stack Images (media stack part 3)

## Summary

The media stack from `05 Completed Jellyfin setup.md` ran mostly on `latest` tags. I pinned each of its seven images to the digest it was already running, so a future `docker compose pull` cannot change versions without me choosing to.

## Why

A tag such as `latest` (or `v3`) is a label the publisher can move. It does not guarantee the newest release, and it can point to different code from one pull to the next. A digest identifies one exact image. I had already hit a stale `latest` with Uptime Kuma and pinned Planka by digest, but had not applied that to this stack.

## Steps

Back up first, with the containers stopped. The archive contains the VPN key and does not include videos.

```bash
cd ~
cp jellyfin/compose.yaml jellyfin/compose.yaml.prepin
sudo docker compose -f jellyfin/compose.yaml stop
sudo tar czf jellyfin-backup-$(date +%F).tar.gz jellyfin
sudo docker compose -f jellyfin/compose.yaml start
```

Read the digest of each running image:

```bash
for c in gluetun jellyfin qbittorrent prowlarr sonarr radarr seerr; do
  id=$(sudo docker inspect -f '{{.Image}}' $c)
  echo "$c: $(sudo docker image inspect -f '{{index .RepoDigests 0}}' $id)"
done
```

In `compose.yaml`, replace each `image:` value with its `name@sha256:...` string. Then validate and apply:

```bash
cd ~/jellyfin
sudo docker compose config --quiet && sudo docker compose up -d
sudo docker compose ps
sudo docker exec qbittorrent curl -s https://am.i.mullvad.net/connected
```

I added a version comment above each `image:` line afterwards. Comments do not affect the running containers.

## Result

The stack came back up after the change and looked to be working.

## Rollback

```bash
cd ~/jellyfin
cp compose.yaml.prepin compose.yaml
sudo docker compose up -d
```

## Upgrading From Now On

One app at a time: read the release notes, back up, change the digest and its comment, then run `sudo docker compose pull <service>` and `sudo docker compose up -d`. Rolling back an app that migrated its database may also require restoring its config from the backup.

## Takeaways

Pinning and upgrading are separate steps. Pinning records what already works. Upgrading is now a deliberate change with a known way back.