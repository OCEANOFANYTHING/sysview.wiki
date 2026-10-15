# Usage

```text
sysview                                  Full overview
sysview sys                              Host / OS / kernel / uptime / load
sysview cpu --json                       CPU info as JSON
sysview mem --units si                   Memory in decimal units
sysview disks                            Disks/partitions + I/O since start
sysview net                              Network totals
sysview procs --top 20                   Top 20 processes by CPU
sysview procs --sort mem -r              Top 20 by memory (ascending)
sysview procs --filter-name code         Only processes matching "code"
sysview vmstat                           vmstat-style summary
sysview sensors                          Temperature sensors (if reported)
sysview ports                            Listening TCP ports (Linux)
sysview battery                          Battery charge / state (Linux)
sysview check --cpu 90 --mem 90          Exit non-zero on a threshold breach
sysview --watch --interval 1             Live refresh every second
sysview serve                            Embedded web dashboard on :8080
```

## Global options

| Flag | Meaning |
|---|---|
| `--top <n>` | Rows for `procs` (default 10) |
| `-w`, `--watch` | Live refresh loop |
| `--interval <s>` | Refresh interval in seconds (default 1.0) |
| `--sort <key>` | `cpu` (default), `mem`, `pid`, `name` |
| `-r`, `--reverse` | Reverse the sort order |
| `--filter-name <s>` | Only processes whose name matches |
| `--filter-user <s>` | Only processes owned by a user |
| `--json` | Machine-readable output |
| `--units <mode>` | `iec` (KiB/MiB, default), `si` (kB/MB), `bytes` |
| `--color <mode>` | `auto` (default), `always`, `never` |

## `serve` options

| Flag | Meaning |
|---|---|
| `--port <n>` | HTTP port (default 8080) |
| `--bind <addr>` | Address to bind (default loopback `127.0.0.1`) |
| `--interface <name>` | Bind to a named interface's IPv4 (e.g. `wlan0`) |
| `--max-procs <n>` | Max processes sent to the dashboard (default 100) |
| `--token <secret>` | Require `?token=<secret>` or `Authorization: Bearer` |
| `--kiosk` | Start in kiosk mode (fullscreen) |
| `--alert-cpu/--alert-mem/--alert-swap <PCT>` | POST when a threshold is crossed |
| `--alert-load <N>` | Alert on the 1-minute load average |
| `--alert-disk <MOUNT:PCT>` | Alert on a mount (`*` = fullest) |
| `--alert-webhook <url>` | ntfy / Slack / Discord / generic JSON target |
| `--alert-cooldown <s>` | Minimum seconds between repeats (default 300) |
| `--tls-cert <file>` / `--tls-key <file>` | Terminate HTTPS in the binary |
| `--cors` | Allow cross-origin reads (for the fleet page) |

## Access keys

```bash
sysview key add --label phone --expires 30d    # generate an expiring key
sysview key add --label wall --scope view      # read-only key
sysview key add --label tv --expires 1y --replace
sysview key list                               # label / masked token / scope / expiry
sysview key rm phone                           # remove by token or label
sysview key expire tv --expires never
sysview key scope wall --scope admin
```

Expiry accepts `7d`, `30d`, `90d`, `6mo`, `1y`, `never`, a bare day count, or a date like `2026-12-31`. See [Security & access](Security-and-access).

## One-shot checks

```bash
sysview check --cpu 90 --mem 90 --disk 90 --quiet
sysview check --cpu 90 --json
```

`check` evaluates the same thresholds as the alert flags against a live sample and exits non-zero on a breach — ideal for cron and CI.
