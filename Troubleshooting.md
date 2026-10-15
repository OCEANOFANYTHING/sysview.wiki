# Troubleshooting

## `401 Unauthorized` on every page / API

A token is configured. Pass it as a query parameter or a header:

```text
http://host:8080/?token=<secret>
Authorization: Bearer <secret>
```

On a server the installer's token lives root-only at `/etc/sysview/env` (`SYSVIEW_TOKEN`); read it with `sudo grep SYSVIEW_TOKEN /etc/sysview/env`. List labelled keys with `sysview key list`.

## `429 Too Many Requests`

Repeated bad tokens from one IP trip a small brute-force budget. Wait out the window, or authenticate correctly — a good token clears the counter. If you got locked out, the wait is short and there is no permanent block.

## The page opens on some devices but not others (LAN)

Usually the network, not sysview:

- Confirm the server is bound to the LAN, not loopback: start with `--bind 0.0.0.0` (loopback is the default).
- Open the chosen port in the host firewall: `ufw allow 8080/tcp`.
- Some phones/tablets silently block a LAN address when the network has no internet — Samsung "Switch to mobile data" and similar features are a common cause. Disable it for that network, or use the device's browser directly.

## The dashboard loads but shows "warming up" / the feed looks stale

By design. Sampling runs only while a dashboard is open, plus a short grace period for reloads — with no viewer for 30 s the sampler is dropped to keep idle memory near zero, and it resumes on the next connect. A `503` "warming up" from `/metrics` (or the first seconds after opening the page) is the sampler waking up. The status bar shows "· Xs ago" and fades when the feed goes quiet (paused, warming up, or offline).

## `serve` won't start / address in use

- If the bind address isn't on any interface yet — e.g. right after boot, before Wi-Fi/DHCP has an IP — `serve` waits up to 30 s for it and then binds, so a pinned LAN address survives reboots. Give it a moment.
- If the port is taken, pick another with `--port`.
- `--interface` and `--bind` conflict; use one.

## High CPU or memory on a busy server

Lower the sampling rate: `sysview serve --interval 3` cuts per-second `/proc` walks by two thirds. The idle footprint is ~2 MB RSS; the sampler is fully dropped while nobody is watching. The systemd unit additionally caps memory at 256 MB.

## Prometheus can't scrape `/metrics`

The endpoint sits behind the same token gate. Pass it as a query parameter (`/metrics?token=<secret>`) or a bearer header. A `503` on the first scrape is the warm-up wake-up described above.

## Windows shows `-` for process owner and `null` for threads

Expected — those fields are not available on Windows and are reported as `-` (CLI) or `null` (JSON). Load average is also Unix-only.

## `sysview update` didn't change the running version

On a hardened systemd install the service user cannot write to `/usr/local/bin`. Run the update as root (`sudo sysview update`) and let `Restart=always` bring the service back, or restart it yourself:

```bash
sudo sysview update && sudo systemctl restart sysview
sysview --version
```

## Keys/settings were lost after an update

They live in the state directory (`SYSVIEW_STATE`, default `$XDG_STATE_HOME/sysview` or `/var/lib/sysview` under systemd) and the token in `/etc/sysview/env`. Updating the binary does not touch them; reinstalling the service preserves the token. If a container or tmpdir wiped the state directory, the dashboard-managed keys/settings are gone — the `SYSVIEW_TOKEN` env key is always still valid.

## Still stuck?

Open an issue with your OS, how you run `serve` (the flags, tokens masked) and what you see: <https://github.com/OCEANOFANYTHING/sysview/issues>.
