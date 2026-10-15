# Installation

sysview ships as **one self-contained binary**. Nothing else is installed to run it — no runtime, no libraries, no Node, no Python. The Linux build is fully static (musl), so the exact same file runs on any distro — Debian, Ubuntu, RHEL, Alpine, headless servers included. Rust is required **only** to build from source, and can be removed afterwards.

## Option 1 — precompiled binary (recommended, no Rust needed)

Download your platform's file from the [Releases](https://github.com/OCEANOFANYTHING/sysview/releases) page and run it directly:

| Platform | File |
|---|---|
| Windows | `sysview-windows-x86_64.exe` |
| Linux (any distro, incl. servers) | `sysview-linux-x86_64-musl` (fully static) |
| macOS (Intel + Apple Silicon) | `sysview-mac-universal` |

```bash
# Linux / macOS
chmod +x sysview-linux-x86_64-musl
./sysview-linux-x86_64-musl
```

Verify the checksums in `SHA256SUMS` on the Release page before running.

## Option 2 — build from source (Rust is build-time only)

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
git clone https://github.com/OCEANOFANYTHING/sysview.git && cd sysview
cargo build --release          # Windows: target\release\sysview.exe
./target/release/sysview       # runs on its own — no Rust needed at runtime
# optional: rustup self uninstall -y     # remove the toolchain; the binary keeps working
```

A recent toolchain is required: the locked `sysinfo` needs rustc ≥ 1.95, and distro compilers are usually behind. For a fully static Linux build, use `bash scripts/build-linux.sh --static`.

The compiled binary never needs Rust again — on a lean server you can build, copy the binary, and remove the toolchain.

## Self-update

An installed sysview updates itself over a bundled HTTPS client (no `git`, `curl` or package manager needed):

```bash
sysview update --check   # is a newer release available?
sysview update           # download, verify SHA256SUMS and swap the binary in place
sysview update --force   # reinstall even when the version already matches
```

The token and settings are untouched, so existing dashboard URLs keep working. The same flow is a button in the dashboard's Settings panel. On Linux under `systemd`, set `Restart=always` so the process comes back after the swap.

See [Deployment](Deployment) for installing on a server.
