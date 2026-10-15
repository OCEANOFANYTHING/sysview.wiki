# Security & access

The `--token` gate applies to **every** endpoint (`/`, `/api/snapshot`, `/metrics`, `/health`, `/fleet`, favicon included) with a constant-time compare. Without a token on a non-loopback bind, anyone who can reach the port can read live system stats — process names, owners, CPU/RAM/disk usage, network traffic — so loopback is the safe default and `0.0.0.0` is the explicit choice.

## Two ways to expose the dashboard

| Access model | How | Remote reach |
|---|---|---|
| **Loopback + SSH tunnel** (default) | `sysview serve` binds `127.0.0.1`; on the laptop run `ssh -N -L 8080:127.0.0.1:8080 user@server` | Only inside the encrypted tunnel — no port is open on the server at all. |
| **All interfaces + firewall + token** | `sysview serve --bind 0.0.0.0 --token <secret>`; `ufw allow 8080/tcp` | Anyone allowed by the firewall can reach the port, but only with the token. |

On startup with `0.0.0.0`, the daemon prints the ready-to-open LAN URL with the token, e.g. `http://<lan-ip>:8080/?token=<secret>`.

## Tokens and keys

Credentials can live in the keys file, in the environment, or both, and each can carry a label, a scope and an expiry.

```bash
sysview key add --label phone --expires 30d
sysview key add --label wall --scope view
sysview key list
sysview key rm phone
sysview key scope wall --scope admin
```

- `SYSVIEW_TOKEN` — a single token (never expires, read-only in the UI).
- `SYSVIEW_KEYS` — `label:token[:expires]` entries, comma- or semicolon-separated.

The keys file and settings file live in a per-user state directory (`$XDG_STATE_HOME/sysview`, `%LOCALAPPDATA%\sysview`, or `~/.local/state/sysview`), overridable with `SYSVIEW_STATE`, `SYSVIEW_KEYS_FILE` and `SYSVIEW_SETTINGS_FILE`. The keys file is re-read only when its size or mtime changes, and the dashboard only ever shows masked tokens.

## Scopes

Each key is `admin` (default) or `view`.

- **admin** — full access, including settings, keys, update and restart.
- **view** — can read the page, snapshot, metrics, health, fleet and interfaces, but every state-changing route answers `403`. Safe to leave on a shared wall display.

## Brute-force throttling

Repeated bad tokens from one IP get `429` after a small budget. A successful auth clears the counter, so an attacker cannot lock out a valid token holder.

## HTTPS in the binary

No reverse proxy needed — point `serve` at a PEM certificate chain and key:

```bash
sysview serve --bind 0.0.0.0 --port 8443 \
  --tls-cert /etc/ssl/sysview/fullchain.pem --tls-key /etc/ssl/sysview/privkey.pem
```

Reuses the rustls already linked for `sysview update` (no new dependency); the key may be PKCS#8, PKCS#1 or SEC1. The TLS handshake is lazy, so a client that connects and leaves costs nothing.

## CORS

`serve --cors` adds `Access-Control-Allow-Origin: *` to read responses only, so a fleet page on another origin can poll the host. Tokens ride the query string, so the browser sends no preflight. Leave it off unless you need it.

## Threshold alerts & webhooks

```bash
sysview serve --bind 0.0.0.0 --token "$TOKEN" \
  --alert-cpu 90 --alert-mem 90 --alert-disk '*:85' \
  --alert-webhook https://ntfy.sh/my-topic --alert-cooldown 300
```

The webhook body is chosen from the URL host: ntfy gets raw text, Slack `{"text": …}`, Discord `{"content": …}`, anything else generic JSON. POSTs run on a short-lived detached thread, so a slow endpoint never stalls sampling. With alerts configured the sampler keeps running even with no dashboard open — otherwise an overnight crossing would never fire; that costs about the same as one open dashboard.
