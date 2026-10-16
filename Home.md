# sysview wiki

**sysview** is a portable, one-shot system stats viewer for **Windows, Linux and macOS**. A single small, self-contained binary gives you a fast CLI overview, a live web dashboard and Prometheus metrics — no runtime, no framework, no installer, no dependencies.

- Website: <https://oceanofanything.github.io/sysview/>
- Downloads: <https://github.com/OCEANOFANYTHING/sysview/releases>
- README: <https://github.com/OCEANOFANYTHING/sysview/blob/main/README.md>
- Architecture: <https://github.com/OCEANOFANYTHING/sysview/blob/main/docs/ARCHITECTURE.md>
- Changelog: <https://github.com/OCEANOFANYTHING/sysview/blob/main/CHANGELOG.md>
- Issues: <https://github.com/OCEANOFANYTHING/sysview/issues>

## Quick start

Download your platform's file from the [Releases](https://github.com/OCEANOFANYTHING/sysview/releases) page and run it:

| Platform | File |
|---|---|
| Windows | `sysview-windows-x86_64.exe` |
| Linux (any distro, incl. servers) | `sysview-linux-x86_64-musl` (fully static) |
| macOS (Intel + Apple Silicon) | `sysview-mac-universal` |

```bash
# Linux / macOS
chmod +x sysview-linux-x86_64-musl
./sysview-linux-x86_64-musl                 # terminal overview
./sysview-linux-x86_64-musl serve           # live web dashboard on http://127.0.0.1:8080
```

## Pages

- [Installation](Installation) — prebuilt binaries, build from source, self-update
- [Usage](Usage) — CLI sections, options and examples
- [Web dashboard](Web-dashboard) — dashboard features, kiosk, themes, settings
- [Security & access](Security-and-access) — tokens, access keys, scopes, TLS, exposure models
- [Metrics](Metrics) — the Prometheus `/metrics` endpoint
- [Deployment](Deployment) — Debian/headless servers, systemd, SSH tunnel
- [Troubleshooting](Troubleshooting) — common questions and fixes
- [Development](Development) — quality gate, layout, contributing

Current version: **v0.4.0**.
