# Metrics

`sysview serve` exposes a Prometheus endpoint at **`/metrics`** (text format 0.0.4, protected by the same token gate).

It covers uptime, load average, CPU, memory, swap, per-mount disk usage and I/O rates, per-interface network totals/rates and per-sensor temperature, with proper label escaping.

```promql
sysview_cpu_usage_percent
sysview_memory_used_percent
sysview_disk_used_percent{mount="C:\\"}
sysview_net_rx_bps{interface="eth0"}
sysview_sensor_temperature_celsius{sensor="cpu 0"}
```

## How it stays cheap

The endpoint decodes the cached snapshot into a minimal typed view — only the fields the metrics use; the process array is counted, not materialized — so there is no intermediate JSON tree to allocate. The sampler serializes each tick into a recycled buffer instead of allocating a fresh payload, so `/metrics` parses on demand and retains nothing.

## Scraping behaviour

While the server is sleeping (no viewers) `/metrics` answers `503` "warming up" and wakes the sampler, exactly like a new dashboard connection. A Prometheus scrape interval therefore keeps a machine being scraped sampling.

## Health check

For uptime monitors, `GET /health` returns a small JSON body:

```json
{ "ok": true, "status": "ok", "version": "0.2.3", "uptime_secs": 12345, "sampling": true }
```

The CLI equivalent for cron/CI is `sysview check --cpu 90 --mem 90 …`, which exits non-zero on a breach.

## Example scrape config

```yaml
scrape_configs:
  - job_name: sysview
    metrics_path: /metrics
    static_configs:
      - targets: ["server-ip:8080"]
    params:
      token: ["<secret>"]
```
