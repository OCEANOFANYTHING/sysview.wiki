# Web dashboard

`sysview serve` starts a small HTTP server built into the binary (no Node, no separate process) that serves a live monitoring page. The modern dark UI is the default; a header button flips to a Windows-95 style **legacy** theme (remembered per browser, or forced with `?legacy=1`).

Open it at `http://<host>:8080/?token=<secret>`.

## What it shows

- **Gauges, charts and sparklines** for CPU, memory, swap, disks, networks, sensors and processes, with per-core CPU bars and usage bars that heat up green → amber → red.
- **Peak markers** — a dashed high-water line and label at the window max, on every chart.
- **Anomaly dots** — the CPU chart marks samples far above a robust baseline (median + 3·MAD).
- **Session stats** — window avg/peak on the CPU header and memory panel.
- **CPU temperature card** — the most CPU-representative sensor as a gauge plus a trend.
- **Load line** and gauge — 1-minute load average relative to core count (Windows shows uptime only).
- **Disk donuts + forecast** — per-mount usage donut, a trend sparkline, and a "full ~Nd / ~Nw" estimate while a disk trends upward.
- **Listening ports & battery panel** (Linux) — TCP listeners and charge / state / time-left.
- **Health score** — a 0–100 header badge weighting CPU, memory, swap and the fullest disk.
- **Alert pulses** — gauge cards and disk rows pulse when a value runs hot.
- **Download** — the "↓" button saves the current snapshot as JSON, built in the browser.

## Kiosk and themes

- Add `&kiosk=1` to the URL, or press **K**, for fullscreen wall-display mode. `--kiosk` starts every session that way. In kiosk the status bar dims after inactivity and an on-screen **Exit** button (or `Esc`) leaves it.
- `?legacy=1` forces the retro theme.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `F` | Fullscreen |
| `K` | Kiosk |
| `P` | Pause / resume |
| `M` | Drop a chart marker |
| `Shift+M` | Clear markers |

## Settings panel

A gear button in the header opens a live panel for the refresh interval, process cap and kiosk default (applied instantly), the network bind / interface / port (with a **restart** button), access-key management, and version / self-update. Everything persists across restarts; refresh interval, process sort and the name/user filter are also remembered in `localStorage`.

## Installable app

A web app manifest lets the dashboard be added to a phone home screen and opened standalone, without browser chrome.

## Idle-friendly by design

Sampling runs only while at least one dashboard is open (plus a short grace period for reloads). With no viewer for 30 s the sampler is dropped and the process returns to near-idle (~2 MB RSS) with the history window intact; it resumes on the next connect. Command lines and environments are never held, so active-session overhead stays around 0.2 MB. On a headless server use `--interval 3` to cut per-second `/proc` walks by two thirds.

## Related

- [Metrics](Metrics) — the Prometheus endpoint
- [Security & access](Security-and-access) — tokens, keys, exposure models
- `/fleet` — a page for watching several hosts at once (host list kept in the browser's `localStorage`)
