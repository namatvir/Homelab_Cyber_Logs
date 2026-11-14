# Migrating Planka to the Raspberry Pi and Fixing Container Restart After Reboot

## Summary

Planka, a self-hosted kanban board, was moved from my Debian laptop to my Raspberry Pi 4. The migration preserved all boards, cards, and uploaded images. After the move, Planka did not come back after a reboot even though a restart policy was configured. The cause was a restart policy that does not cover clean shutdowns, combined with a compose file edit that had not been applied to the existing container. Both are fixed.

## Environment

| Role | OS |
|---|---|
| Source host, Docker | Debian |
| Destination host, Docker, Pi-hole | Raspberry Pi OS Lite, aarch64, 8 GB RAM |

Both machines are on a Tailscale tailnet. SSH on each is bound to its Tailscale IP only (see `01-tailscale-ssh-hardening.md` and `02-tailscale-ssh-boot-fix.md`). Planka runs as two containers: the Planka application and Postgres 16 (`postgres:16-alpine`).

## Migration Approach

The goal was to move the data, not rebuild from scratch, since the instance already held real content. Planka stores text in Postgres and uploaded files (attachments, avatars, backgrounds) in a separate Docker volume, so each needed its own backup.

**Pin the exact version.** Planka runs database migrations at startup, so restoring a dump into a different version can fail. Io's compose file used a moving tag, which does not identify a version. I read the registry digest of the image Io was running and pinned that on the Pi:

```bash
docker image inspect ghcr.io/plankanban/planka:latest --format '{{index .RepoDigests 0}}'
```

The resulting `ghcr.io/plankanban/planka@sha256:...` string went into the Pi's compose file as the `image:` value. Planka publishes multi-architecture images, so Docker selected the ARM build automatically. The Postgres major version was kept at 16 for the same reason.

**Back up the database with a dump.** On Io:

```bash
docker compose exec -T postgres pg_dump -U postgres planka > ~/planka-backup.sql
```

My first attempt produced an empty file. The Postgres container on Io was stopped, so the command failed, but the shell's `>` redirect had already created the output file. The error message was the only sign of a problem. The lesson: a backup file existing proves nothing, so check its size and the first lines (`head -5`). After starting the containers with `docker compose up -d`, the dump was 83 KB.

**Back up the uploads volume.** A throwaway container mounted the volume and wrote a tarball into the current folder:

```bash
docker run --rm -v planka_data:/data -v $(pwd):/backup alpine tar czf /backup/planka_data.tar.gz -C /data .
```

The result was 315 KB. I also archived the Postgres data volume but chose not to use it. A raw copy of live database files is tied to the Postgres build and architecture that wrote them, was taken while the database was running, and the move was from x86 to ARM. The SQL dump is the portable and consistent option, so the raw archive stayed on Io as a fallback only.

**Transfer.** Both files were copied over the Tailscale address with `scp`, and sizes were compared on the Pi after transfer.

**Configure on the Pi.** The compose file was copied to `/opt/planka` and edited in three places: the pinned image digest, `BASE_URL` set to the Pi's Tailscale address, and the published port bound to the Pi's Tailscale IP. A copied compose file keeps the source machine's IP in the port line, which would make the container fail to start on the new host. Binding to the Tailscale IP keeps the app off the LAN, the same reasoning as the SSH `ListenAddress` restriction.

**Restore in order.** Order matters, because starting Planka against an empty database creates a schema that conflicts with the restore.

```bash
docker compose up --no-start
docker compose start postgres
docker compose exec -T postgres psql -U postgres planka < ~/planka-backup.sql
docker compose exec postgres psql -U postgres planka -c '\dt'
docker run --rm -v planka_data:/data -v $HOME:/backup alpine tar xzf /backup/planka_data.tar.gz -C /data
docker compose start planka
```

The `\dt` listing confirmed the tables existed before starting the application. After startup, login worked and all boards, cards, and images were present.

## Problem: Planka Did Not Return After Reboot

After a cold reboot, only the Postgres container was running. Planka showed `Exited (0)`.

**First hypothesis, wrong.** I suspected the same boot ordering race as the SSH issue: Docker trying to bind a port on the Tailscale IP before Tailscale created the interface. Searching Docker's boot log for bind errors found none, and the `nft` warnings were harmless firewall cleanup messages. That ruled it out.

**What the evidence said.** Exit code 0 means a clean exit, which is what happens when Docker stops a container during shutdown. The question was why it was not started again at boot. Inspecting the stored policy answered it:

```bash
docker inspect planka-planka-1 --format '{{.HostConfig.RestartPolicy.Name}}'
```

It returned `on-failure`. That policy restarts a container only after it exits with an error, so a clean shutdown never triggers it. The compose file I started from had `on-failure` on both services. I had changed the setting in the file, but a compose file edit does not alter containers that already exist. Postgres had been recreated and picked up the new policy, while Planka had not.

**Fix.** Confirm that each service has exactly one `restart: unless-stopped` line, then recreate the containers:

```bash
docker compose up -d
```

`unless-stopped` restarts the container after any exit, including a clean shutdown, unless I stopped it manually. After a full poweroff and power-on, both containers came back without intervention.

## Verification

Both containers were running after a cold reboot with no manual commands, and the Planka web interface loaded with all data intact at the Tailscale address. The Postgres container publishes no ports (`5432/tcp` only, no host mapping), so it is reachable only inside the compose network.

Not yet verified: that Planka refuses connections on the Pi's LAN address from a device with Tailscale off. I confirmed the port binding in the configuration, and the external test remains to be done.

## Takeaways

Editing a compose file changes the definition, not running containers, so `docker compose up -d` is what applies it. A restart policy needs to match the failure it is meant to cover, and `on-failure` does not cover a clean shutdown. Inspecting the actual stored value (`docker inspect`) was faster than re-reading the file. A confident first hypothesis is not evidence, and the boot log ruled mine out. For migrations, a logical dump plus a pinned version is safer than copying raw database files across architectures.

## Future Plans

1. Verify isolation: with Tailscale off on a phone, confirm `http://<pi-lan-ip>:3000` is refused, and confirm `sudo ss -tlnp | grep 3000` shows only the Tailscale address.
2. Write and schedule the Planka backup script on Europa (daily `pg_dump` plus the uploads volume, `-T` flag and `cd /opt/planka` for cron, old copies pruned), then test one full restore onto a throwaway instance.
3. Migrate Uptime Kuma to pi with the same method: stop the container so its SQLite file is not copied mid-write, archive the data, pin the version, bind the port to the Tailscale IP, set `unless-stopped`, and fix monitors that pointed at the laptop's addresses. (Kuma will then be moved to another machine since running kuma on the same machine with the other services does not help if machine goes down, but not urgent early in this homelab, seen in point 6)
4. Stop the Planka and Kuma containers on laptop once both run on pi and a backup exists, so I never edit the wrong copy.
5. Delete the leftover `.sql` and `.tar.gz` files on both machines after the Pi's copy has been trusted for a few days, keeping one deliberate backup elsewhere.
6. Note that Kuma on the same host as Pi-hole cannot report that host being down. A second always-on machine should eventually run Kuma.
7. Write up the Pi-hole fix (Docker listening mode) and update the Roadmap and Runbook boards.