# Deployment

## Debian / headless server (systemd)

The repo ships two scripts: build (`scripts/build-linux.sh`) and install (`scripts/setup-debian.sh`). Use the fully static musl binary. A complete headless install over SSH is three commands:

```bash
# from any workstation (download sysview-linux-x86_64-musl + setup-debian.sh first)
scp sysview-linux-x86_64-musl scripts/setup-debian.sh root@server:/tmp/
ssh root@server 'bash /tmp/setup-debian.sh /tmp/sysview-linux-x86_64-musl'
```

The installer:

- puts `sysview` in `/usr/local/bin`,
- generates an access token (persisted root-only in `/etc/sysview/env`),
- installs a hardened systemd service, **enabled at boot** (comes back by itself after a reboot or power outage with the same token/port),
- restarts on any crash and enforces a 256 MB memory ceiling.

It defaults to loopback (`BIND=127.0.0.1`), so the printed URL is local — reach it over an SSH tunnel, or rerun with `BIND=0.0.0.0` to expose it on the LAN (the token is always required).

The service's writable state (`SYSVIEW_STATE=/var/lib/sysview`, via systemd `StateDirectory=sysview`) holds dashboard-managed keys and settings; the `SYSVIEW_TOKEN` from `/etc/sysview/env` is the always-valid admin token and shows as read-only in the UI.

### Installer overrides

| Var | Default | Meaning |
|---|---|---|
| `BIND` | `127.0.0.1` | Listen address (`0.0.0.0` = expose on the LAN) |
| `PORT` | `8080` | Listen port (keep ≥ 1024) |
| `INTERVAL` | `1` | Server sampling seconds (`3` = lighter 24/7 load) |
| `MAX_PROCS` | `100` | Dashboard process rows |
| `TOKEN` | auto | Access token; persists across reinstalls |
| `KIOSK` | `0` | `1` = start every session in kiosk mode |

## Service installer (any platform)

The install script above is the Debian-specific, most-tuned path. When you would
rather not manage a unit by hand, `sysview service` writes one for the supervisor
the host already has — systemd, launchd, or the Windows Task Scheduler:

```bash
sysview service install --print          # show the unit and the commands, change nothing
sudo sysview service install --system    # machine-wide (systemd system unit / LaunchDaemon / SYSTEM task)
sysview service install                  # current user (systemd --user / LaunchAgent / ONLOGON task)
sysview service status
sysview service uninstall
```

The generated unit uses the same systemd hardening directives as
`scripts/setup-debian.sh`, gives the service its own token, and keeps that token
out of the process table where the platform allows it (`0600` environment file on
Linux, `0600` plist on macOS). On Windows the token has to travel as a
`--token` argument in the task definition, so a task created with `--system` is
readable by Administrators only — that is a Task Scheduler property, not a choice
this tool makes.

## SSH tunnel instead of an open port

```bash
BIND=127.0.0.1 bash /tmp/setup-debian.sh /tmp/sysview-linux-x86_64-musl
# on the workstation, keep this running:
ssh -N -L 8080:127.0.0.1:8080 user@server
# then open http://localhost:8080/?token=<secret>
```

## Building on the server

```bash
sudo apt install -y git curl build-essential
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
git clone https://github.com/OCEANOFANYTHING/sysview.git && cd sysview
sudo bash scripts/build-linux.sh --static
sudo bash scripts/setup-debian.sh dist/sysview-linux-x86_64-musl
```

`--static` links musl for a self-contained binary (the default build is glibc). Either needs a recent toolchain (rustc ≥ 1.95) — use rustup. Rust is build-time only; uninstalling it afterwards is safe.

## Manual background run (no systemd)

`serve` never reads stdin, so a plain SSH background job works — but detach it or it dies on logout:

```bash
nohup sysview serve --bind 0.0.0.0 --port 8080 --token "$TOKEN" \
  </dev/null >>/var/log/sysview.log 2>&1 &
disown
pgrep -a sysview
tail -f /var/log/sysview.log
```

## Day-2 operations

```bash
systemctl status sysview      # runtime state
journalctl -u sysview -f      # live logs (startup banner prints the URL)
systemctl restart sysview
sudo bash /tmp/setup-debian.sh --uninstall   # stop + remove everything
```

## Hardening

The unit runs as a throwaway unprivileged user (`DynamicUser`) with `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`, `ProtectKernelTunables/Modules/Logs`, `ProtectControlGroups`, `ProtectHostname`, `RestrictSUIDSGID`, `LockPersonality`, `RestrictNamespaces`, `RestrictRealtime`, a 256 MB `MemoryMax` ceiling, and `Restart=always`. Run `systemd-analyze security sysview` to inspect the effective sandbox.

Two syscall/filesystem restrictions are deliberately **not** set:

- `ProcSubset=pid` would hide `/proc/meminfo`, `/proc/stat`, `/proc/net/dev` and `/proc/diskstats` from the sampler, which are needed.
- `MemoryDenyWriteExecute` was not demonstrated compatible on a real host, so it is left for operators who can verify it.

On the non-loopback model, allow the chosen port through a host firewall: `ufw allow 8080/tcp`.

## Updating a deployment

```bash
sudo sysview update            # self-update: download, verify SHA256SUMS, swap in place
sudo systemctl restart sysview # or rely on Restart=always
```

Your token and settings are untouched, so existing dashboard URLs keep working.
