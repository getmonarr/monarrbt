# Changelog

All notable changes to `monarr-bt` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-07

First standalone public pre-release of `monarr-bt` (Tier 1 private-tracker release series).

### Added

- **Pure-Rust Private-Tracker BitTorrent Engine (`monarr-bt`):**
  - `#![forbid(unsafe_code)]`, `panic = "abort"`, pure-Rust `rustls` + `ring` TLS/crypto (zero OpenSSL).
  - Immutable compile-time wire identity derived from `CARGO_PKG_VERSION`: HTTP `User-Agent: Monarr/0.1.0` and 20-byte Peer-ID prefix `-MN0100-` (`MonarrError::Policy` fail-closed on spoofing attempts).
  - Compile-time removal of public discovery (`bt-public-discovery` excluded from default features; `PUBLIC_DISCOVERY_COMPILED == false`, zero DHT/PEX/LSD/BEP-9 magnet/WebSeed code paths in release binaries).
  - Full private-tracker BEP support: BEP-3, BEP-6 (Fast Extension), BEP-7 (dual-stack hints), BEP-12 (multitracker with BEP-27 single-tracker isolation), BEP-15 (UDP trackers & scrape), BEP-23 (compact peers), BEP-27 (`private=1` isolation + parked `event=stopped` delivery), BEP-31 (`retry in`), BEP-47 (padding files), BEP-48 (scrape), BEP-52 (hybrid v1/v2 metainfo), and MSE/PE protocol encryption.
  - Fail-closed admission guards: `[daemon].require_private_torrents = true`, `use_default_strict_whitelist = true` (`broadcasthe.net`, `landof.tv`, `passthepopcorn.me`), configurable `blocked_trackers`, and `net_guard` SSRF + `[bt].bind_interface` (`SO_BINDTODEVICE`/`IP_BOUND_IF`) + `[bt].proxy_url` (`socks5://`/`socks5h://` TCP-only) kill-switches.
- **Storage, Durability & Shutdown:**
  - Automatic hardlink Copy-on-Write (`break_hardlink_cow`) when `nlink > 1`, `O_NOFOLLOW` file opens, and `ensure_no_symlink_escape` containment checks across `download_roots`.
  - Crash-atomic `0600`/`0700` compact resume persistence (`state/{hash}.json`, schema version `1`), `.torrent` archiving, `renames/{hash}.json` manifests, and `.corrupt` quarantine.
  - SQLite persistence (`monarr-bt.db`) with `PRAGMA locking_mode = EXCLUSIVE` (no `-shm` files), `PRAGMA synchronous = FULL`, and 3-second graceful shutdown WAL truncation.
  - Bounded parallel graceful shutdown (`flush_stopped_announces`: up to 64 concurrent `event=stopped&numwant=0` flushes under an 8-second global / 4-second per-entry budget) and O(1)-lock-cost `BtEngineSummaryTelemetry`.
- **Adaptive Performance & 256 MiB Container Envelope:**
  - `ContainerMemoryBudget` auto-detecting Linux cgroup v2/v1 limits (`<= 384 MiB` constrained NAS profile).
  - 54 live atomic tuning dials (48 RL-tunable + 6 config-leashed operational caps) managed by a 5-second causal window controller, Discounted UCB1 contextual bandit (`large_fast`, `small_swarm`, `slow_rare`, `seeding`), and 5% regression canary auto-rollback.
- **Standalone CLI & HTTP/MCP Control Plane:**
  - CLI subcommands: `init`, `verify-config`, `serve`, `mcp` (`--connect` HTTP bridge or embedded `stdio`), `status`, `doctor`, and `add`.
  - Authenticated HTTP endpoints (`Authorization: Bearer`): `POST /mcp` (2 MiB / depth-32 bounded JSON-RPC 2.0), `GET /metrics` (Prometheus 0.0.4), `GET /api/v1/status`, `GET /api/v1/doctor` (10 security/health checks), plus unauthenticated `GET /healthz`.
  - Least-privilege default MCP toolsets (`["core", "bt", "transfers"]`), two-phase single-use `confirm_token` gating for destructive mutations, `untrusted_external_data` fencing, and automatic secret/passkey redaction.
- **Optional `--qbit` WebAPI v2 Compatibility Shim (`monarr-qbit-compat`):**
  - Opt-in (`[qbit].enabled = false` by default; `monarr-bt init --qbit` / `serve --qbit`) qBittorrent v5.0.0 WebAPI v2.11.2 router for Sonarr, Radarr, and `cross-seed`.
  - Non-anonymous fail-closed authentication, 5-attempt IP login lockout (`429`), `Origin`/`Referer` CSRF protection, SSRF + redirect-hop validation, `download_roots` path containment, `setPreferences` refusal of DHT/PEX/LSD, and `DeletePolicy::SafeHardlink` on `deleteFiles=true`.
- **Deployment, Verification & Supply Chain:**
  - Multi-stage Alpine static musl `Dockerfile`, hardened `docker-compose.yml`, `deploy/monarr-bt.example.toml`, and `deploy/monarr-bt.service`.
  - Isolated Docker interop lab (`monarr-bt` <-> qBittorrent 5.0.4 <-> Transmission 4.0.6 + `tracker_oracle.py` + `tcpdump` PCAP zero-leak audit) and multi-day soak harness (`scripts/bt_interop_lab/`).
  - Release pipeline building static `x86_64`/`aarch64` musl and `aarch64-apple-darwin` binaries, multi-arch `ghcr.io/getmonarr/monarrbt` OCI images, CycloneDX SBOMs, `cargo-tree` records, SLSA build provenance, and Cosign signatures.

[Unreleased]: https://github.com/getmonarr/monarrbt/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/getmonarr/monarrbt/releases/tag/v0.1.0
