# Development

## Layout

```text
src/
  main.rs       CLI parsing (clap) + section dispatch
  collect.rs    sampling: WebState, lean warmup, HostFacts cache
  model.rs      serialized snapshot types
  render.rs     terminal output (human + JSON)
  serve.rs      HTTP server, routes, auth/scopes/throttle, alerts, TLS, CORS
  keys.rs       access keys, scopes, expiry
  update.rs     rustls HTTPS client (self-update + webhook POSTs)
  iface.rs      interface listing: -> IPv4 resolution, [lan?]/[wifi?] name guess
web/
  dashboard.html  embedded dashboard (include_str!, ES5)
  fleet.html      multi-host page
docs/ARCHITECTURE.md  sampling model, idle lifecycle, HTTP protocol, /metrics pipeline
```

The dashboard is a single embedded HTML file compiled into the binary with `include_str!` — no separate build step, no Node. The client is deliberately ES5 (no framework, no CSS Grid/flexbox) so it renders on old browsers. After editing it, rebuild the release binary before deploying.

## Quality gate

```bash
# Full gate (fmt, check, test, clippy native + Linux, release build).
# Installs rustfmt / the Linux target on demand when cargo came from rustup:
bash scripts/check-gate.sh

# ...or run the steps directly:
cargo fmt -- --check              # rustfmt gate
cargo test                        # unit + integration tests
  cargo clippy -- -D warnings       # zero-warning lint gate (fmt + clippy + test run on every push/PR; see .github/workflows/ci.yml)
cargo check  --target x86_64-unknown-linux-gnu   # compile-check the Linux branch on any host
cargo clippy --target x86_64-unknown-linux-gnu -- -D warnings
cargo build --release             # production binary (single file)
bash scripts/build-linux.sh --static            # fully static musl release
```

Notes:

- The bundled HTTPS client uses rustls with the compact `ring` provider; the musl target therefore needs a musl C compiler (CI installs `musl-tools`).
- The Linux target cannot be built on a bare Windows host (the C/asm toolchain is missing) — CI covers it.

## Design constraints

Keep the project's promises intact when changing code:

- **One static binary, no new runtime deps.** Prefer the standard library and what is already linked; never add a dependency for a few lines.
- **One-shot CLI + embedded server.** No daemon, no external process, no config file required.
- **Small idle footprint.** Sampling must pause when nobody is watching; per-tick work on the serve path must stay allocation-light and bounded (no unbounded in-RAM history, no per-process `/proc` reads the dashboard doesn't show).
- **Token gate everywhere.** Any new route must sit behind auth and honour the `view`/`admin` scope rules (`view` gets `403` on state-changing routes).

See `docs/ARCHITECTURE.md` for the sampling model, idle lifecycle, HTTP protocol and `/metrics` pipeline in detail.

## Releasing

Push a tag and the [release workflow](https://github.com/OCEANOFANYTHING/sysview/blob/main/.github/workflows/release.yml) builds and attaches the precompiled binaries (Windows, Linux musl-static, macOS universal) plus `SHA256SUMS`:

```bash
# bump Cargo.toml + CHANGELOG.md, commit, then:
git tag v0.3.0 && git push origin v0.3.0
```

The workflow can also be run manually (`workflow_dispatch`), which builds the artifacts without publishing a release.

## Sponsor

Sponsored & developed by [N&D Co — Brand & Growth Agency](https://ndcompany.in).
