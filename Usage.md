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
sysview top                              Full-screen live process monitor
sysview export --format prometheus        The /metrics body, from the CLI
sysview export --format csv --section disks
                                         CSV for one section
sysview diff before.json                 Compare a snapshot with the live host
sysview cgroup                           cgroup v2 limits (Linux)
sysview gpu                              GPUs the kernel reports (Linux)
sysview service install                  Run the dashboard as an OS service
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
| `--history-file <file>` | Append every sample as one JSON line and replay the tail on start, so charts survive a restart (trimmed to the newest window) |
| `--qr` | Print a scannable QR code for the dashboard URL after the banner |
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

## Live process monitor

```bash
sysview top
```

Keys: `q` (or `Q`, Esc, Ctrl+C) quits, `c`/`m`/`p`/`n` sort by CPU, memory, pid or name, `r` reverses the order and `+`/`-` grow or shrink the list by 5 rows. It starts from the same `--sort`/`--top` you passed and restores your terminal on exit, including after Ctrl+C. When stdin is not a terminal it keeps refreshing with no keys, so it is still useful in a pipe or a log.

## Comparing and exporting

```bash
sysview export --format prometheus > metrics.txt   # the same body as /metrics
sysview export --format csv --section procs > procs.csv
sysview diff before.json                            # before.json vs. the live host
sysview diff before.json after.json
```

`export` sections are `host`, `disks`, `procs` and `net`. `diff` compares host-level metrics only — a snapshot's process table is already truncated to `--top`, so rows are not compared; mounts and interfaces that appeared or disappeared are marked `(new)` / `(gone)`, and a reboot shows up as a flag. Snapshots written by PowerShell (`>` produces UTF-16) are read correctly.

## Containers and GPUs (Linux)

```bash
sysview cgroup    # cpu.max quota, memory/PID counters, PSI stall pressure
sysview gpu       # DRM cards: driver, VRAM and busy percent where sysfs has them
```

`cgroup` reads the cgroup v2 node this process is in, so on a container it reports the limits that actually apply instead of the host's totals; on a host without cgroup v2 it says so. `gpu` reports only figures the kernel really exposes — amdgpu and Intel publish VRAM and busy percent, the proprietary NVIDIA driver publishes neither, so such a card is listed without invented numbers.

## Running as a service

```bash
sysview service install --print          # show the unit and commands, change nothing
sudo sysview service install --system    # systemd unit / launchd daemon / SYSTEM task
sysview service install                  # current user (systemd --user, LaunchAgent, ONLOGON task)
sysview service status
sysview service uninstall
```

One flag chooses the supervisor the host already has: systemd (with the same hardening as `scripts/setup-debian.sh`), launchd, or the Windows Task Scheduler. The generated service owns its own token, kept out of the process table where the platform allows it (a `0600` env file on Linux, a `0600` plist on macOS). `--print` is the safe way to inspect what would be written.
