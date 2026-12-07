# monarr-bt

**A pure-Rust, private-tracker-only BitTorrent daemon with an AI-native MCP control plane, optional qBittorrent WebAPI v2 shim, and zero public-swarm code compiled in.**

[![CI](https://github.com/getmonarr/monarrbt/actions/workflows/ci.yml/badge.svg)](https://github.com/getmonarr/monarrbt/actions/workflows/ci.yml)
[![Release](https://github.com/getmonarr/monarrbt/actions/workflows/release.yml/badge.svg)](https://github.com/getmonarr/monarrbt/releases)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE-MIT)
[![Rust: 1.88+](https://img.shields.io/badge/rust-1.88%2B-orange.svg)](https://www.rust-lang.org/)
[![#![forbid(unsafe_code)]](https://img.shields.io/badge/%23!%5Bforbid(unsafe__code)%5D-enforced-brightgreen.svg)](docs/ARCHITECTURE.md)
[![Private Trackers Only](https://img.shields.io/badge/trackers-private%20only%20(zero%20DHT%2FPEX%2FLSD)-critical.svg)](docs/TRACKER_COMPLIANCE.md)
[![Bug Bounty: $1,000 ETH Pool](https://img.shields.io/badge/bug%20bounty-%241%2C000%20ETH%20pool-blueviolet.svg)](BOUNTY.md)

`monarr-bt` is a standalone, single-binary BitTorrent engine (`Monarr/0.1.0`, Peer-ID prefix `-MN0100-`) built for **private-tracker safety**, **hardlink-preserving NAS deployments**, and **agentic automation** via the Model Context Protocol ([MCP](docs/MCP_GUIDE.md)).

---

## Why `monarr-bt`?

Most BitTorrent clients ship DHT, PEX, LSD, and magnet metadata exchange enabled or compiled in by default, expose unauthenticated or LAN-bypassed WebUIs, and lack native structured telemetry for AI coding agents and seedbox automation. `monarr-bt` takes a **compile-time fail-closed** approach:

- **Zero Public Discovery Compiled In:** `bt-public-discovery` is omitted from default builds (`PUBLIC_DISCOVERY_COMPILED == false`). There are no runtime DHT, PEX, LSD, BEP-9 magnet, or WebSeed code paths in release binaries.
- **Immutable Honest Wire Identity:** Compiled directly from `CARGO_PKG_VERSION` (`Monarr/0.1.0` / `-MN0100-`). Spoofing other clients (`-qB...`, `-TR...`) or overriding identity via config fails closed at startup.
- **Private-Only Admission & Strict-Whitelist Interlock:** Rejects `magnet:` links and `private=0` `.torrent` payloads by default (`[daemon].require_private_torrents = true`), and ships with `use_default_strict_whitelist = true` blocking `broadcasthe.net`, `landof.tv`, and `passthepopcorn.me` until explicit staff whitelisting.
- **Memory-Safe & NAS-First:** `#![forbid(unsafe_code)]`, `panic = "abort"`, `rustls` + `ring` (zero OpenSSL), auto-detected cgroup memory budgets (`256 MiB` container envelope), hardlink copy-on-write (`break_hardlink_cow` when `nlink > 1`), and bounded parallel `event=stopped&numwant=0` shutdown (`8s` global budget).
- **MCP-Native + `*arr` Drop-In Ready:** Exposes authenticated Streamable HTTP (`POST /mcp`) and `stdio` MCP control out of the box, plus an opt-in `--qbit` `/api/v2/*` compatibility server for Sonarr, Radarr, and `cross-seed`.

### Client Comparison

| Capability | `monarr-bt` | qBittorrent | Transmission |
|---|---|---|---|
| **Language & Memory Safety** | Pure Rust (`#![forbid(unsafe_code)]`) | C++ (`libtorrent`) | C / C++ |
| **DHT / PEX / LSD / Magnets** | **Compiled out** in release builds | Runtime toggle | Runtime toggle |
| **Wire Identity Anti-Spoofing** | **Compile-time locked** (`Monarr/0.1.0`, `-MN0100-`) | Static binary ID | Static binary ID |
| **AI / Agent Control Plane** | **Native MCP** (HTTP `/mcp`, `stdio`, `mcp --connect`) | None built-in | None built-in |
| **Two-Phase Destructive Confirm** | **Built-in** (`confirm_token`, 300s TTL) + data fencing | None | None |
| **Hardlink CoW & `SafeHardlink`** | **Automatic** (`nlink > 1` CoW before piece write; `SafeHardlink` delete) | Manual / external scripts | Manual |
| **`*arr` / `cross-seed` Compat** | Opt-in hardened `--qbit` `/api/v2/*` shim | Native WebAPI v2 | Native RPC |
| **Self-Tuning Engine** | **54 atomic dials** + Discounted UCB1 RL + 5% canary rollback | Manual / libtorrent presets | Static settings |
| **Static musl Binary + Cgroup Fit** | **Yes** (`~15 MiB` static PIE, `256 MiB` RAM cap) | Dynamic / heavier C++ RSS | Dynamic C/C++ |

---

## 60-Second Quickstart

### Option 1: Docker Compose (`ghcr.io/getmonarr/monarrbt`)

The [docker-compose.yml](docker-compose.yml) file runs `monarr-bt` as non-root `1000:1000` with a read-only root filesystem, `256 MiB` memory limit, `cap_drop: ALL`, and `stop_grace_period: 20s` for clean tracker `stopped` flushes.

```bash
# 1. Prepare host config and download directories
mkdir -p config/data config/bt-resume downloads
chmod 0700 config config/data config/bt-resume

# 2. Initialize a 0600 config with a 64-hex-char MCP bearer token
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD/config:/config" \
  ghcr.io/getmonarr/monarrbt:v0.1.0 init --dir /config

# 3. Start the daemon (binds HTTP/MCP to 127.0.0.1:8790 and BT to 6881/tcp+udp)
# During 0.1.x pre-releases use :v0.1.0 (or `docker compose up -d --build`); GA publishes :latest
MONARR_BT_IMAGE=ghcr.io/getmonarr/monarrbt:v0.1.0 docker compose up -d

# 4. Verify health & private-tracker compliance
docker compose exec monarr-bt /usr/local/bin/monarr-bt doctor --config /config/monarr-bt.toml
```

> **Note:** `docker-compose.yml` defaults `MONARR_BT_IMAGE` to `ghcr.io/getmonarr/monarrbt:latest` (published starting with GA `>= 0.2.0` releases). For `v0.1.0` pre-releases, pass `MONARR_BT_IMAGE=ghcr.io/getmonarr/monarrbt:v0.1.0` or build locally from the root [Dockerfile](Dockerfile) via `MONARR_BT_IMAGE=monarr-bt:local docker compose up -d --build`.

### Option 2: Prebuilt Static Binary (Linux musl / macOS)

Download the archive for your platform (`x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl`, or `aarch64-apple-darwin`) from [GitHub Releases](https://github.com/getmonarr/monarrbt/releases), verify its signature (see [Supply-Chain Verification](#supply-chain-verification)), and run:

```bash
tar -xzf monarr-bt-v0.1.0-x86_64-unknown-linux-musl.tar.gz
sudo install -m 0755 monarr-bt-v0.1.0-x86_64-unknown-linux-musl/monarr-bt /usr/local/bin/monarr-bt

# Generate 0700 directories, 0600 monarr-bt.toml, and print ready-to-paste MCP snippets
monarr-bt init --dir ./monarr-bt-data

# Validate configuration & security boundaries
monarr-bt verify-config --config ./monarr-bt-data/monarr-bt.toml

# Start the daemon
monarr-bt serve --config ./monarr-bt-data/monarr-bt.toml
```

In a second terminal, inspect live status, run compliance diagnostics, or add a `private=1` `.torrent` file:

```bash
monarr-bt status --config ./monarr-bt-data/monarr-bt.toml
monarr-bt doctor --config ./monarr-bt-data/monarr-bt.toml
monarr-bt add ./release.torrent --config ./monarr-bt-data/monarr-bt.toml --category tv
```

### Option 3: Install or Build with Cargo (Rust 1.88+)

```bash
# Install directly from GitHub
cargo install --locked --git https://github.com/getmonarr/monarrbt monarr-bt-cli

# Or build from a local clone (always keep bt-public-discovery disabled)
git clone https://github.com/getmonarr/monarrbt.git
cd monarrbt
cargo build --release --locked -p monarr-bt-cli --bin monarr-bt --no-default-features
./target/release/monarr-bt --version
# monarr-bt 0.1.0 (wire: Monarr/0.1.0, peer_id: -MN0100-)
```

---

## MCP Integration (AI Agents & Automation)

`monarr-bt` embeds `monarr-mcp` (152 tools across 10 toolsets workspace-wide) scoped by default to least-privilege standalone toolsets `["core", "bt", "transfers"]` — exposing **41** tools in `tools/list` (**28** active standalone tools plus **7** read-only `monarr://*` resources and **4** prompts; full-Monarr media/guardian/`*arr` tools fail closed with `MODULE_NOT_COMPILED`).

### 1. Streamable HTTP (`POST /mcp`) — Recommended with `monarr-bt serve`

`monarr-bt init` generates a 64-hex-character `[mcp].auth_token`. Connect Cursor, Windsurf, or any HTTP MCP client to `http://127.0.0.1:8790/mcp`:

```json
{
  "mcpServers": {
    "monarr-bt": {
      "serverUrl": "http://127.0.0.1:8790/mcp",
      "headers": {
        "Authorization": "Bearer <64-hex-char-token-from-monarr-bt-init>"
      }
    }
  }
}
```

### 2. Stdio Bridge (`mcp --connect`) — Claude Desktop / Stdio Clients

Because `monarr-bt.db` opens with `PRAGMA locking_mode = EXCLUSIVE`, two processes cannot open the database simultaneously. When `monarr-bt serve` is running, use `mcp --connect` to bridge `stdio` JSON-RPC 2.0 to the daemon's HTTP `/mcp` endpoint (reading the token from `MONARR_BT_TOKEN` or `--config`):

```json
{
  "mcpServers": {
    "monarr-bt": {
      "command": "monarr-bt",
      "args": [
        "mcp",
        "--connect",
        "http://127.0.0.1:8790/mcp",
        "--config",
        "/path/to/monarr-bt-data/monarr-bt.toml"
      ]
    }
  }
}
```

### 3. Embedded Stdio Mode (No Separate `serve` Process)

If you want the MCP client itself to own the daemon lifecycle without running `monarr-bt serve`:

```json
{
  "mcpServers": {
    "monarr-bt": {
      "command": "monarr-bt",
      "args": [
        "mcp",
        "--config",
        "/path/to/monarr-bt-data/monarr-bt.toml"
      ]
    }
  }
}
```

See the [MCP Integration Guide](docs/MCP_GUIDE.md) and [MCP & REST API Agent Guide](docs/MCP_AND_API_AGENT_GUIDE.md) for the complete tool inventory, two-phase `confirm_token` protocol, untrusted-data fencing, Prometheus `/metrics`, and `/api/v1/{status,doctor}` schemas.

---

## Optional `--qbit` WebAPI v2 Compatibility (`Sonarr`, `Radarr`, `cross-seed`)

Need drop-in compatibility for `*arr` automation or `cross-seed`? Enable the optional qBittorrent WebAPI v2.11.2 (`v5.0.0`) shim either at init or startup:

```bash
# Enable in generated monarr-bt.toml (optionally mount under /qbit)
monarr-bt init --dir ./monarr-bt-data --qbit
monarr-bt init --dir ./monarr-bt-data --qbit --qbit-url-base /qbit

# Or toggle at runtime over an existing config (requires [qbit].password or [mcp].auth_token)
monarr-bt serve --config ./monarr-bt-data/monarr-bt.toml --qbit
```

- **Sonarr / Radarr:** Host `127.0.0.1`, Port `8790`, URL Base `(empty)` or `/qbit`, Username `admin`, Password `<[qbit].password or [mcp].auth_token>`.
- **`cross-seed` (`config.js`):**
  ```js
  torrentClients: ["qbittorrent:http://admin:<password>@127.0.0.1:8790"],
  ```

### Fail-Closed `--qbit` Protections

Unlike permissive compatibility shims, `[qbit]` is **disabled by default** (`enabled = false`) and enforces strict boundaries whenever enabled:

- **Zero Anonymous Access:** Startup fails closed if neither `[qbit].password` nor `[mcp].auth_token` is set; non-loopback `http_bind` requires a strong `>= 16`-character secret. Setting a dedicated `[qbit].password` completely isolates `*arr` credentials from MCP/admin endpoints (`/mcp`, `/metrics`, `/api/v1/*`).
- **Brute-Force & CSRF Defense:** 5 failed login attempts lock out the client IP with `429 Too Many Requests` + `Retry-After` (60s); cross-origin cookie-authenticated mutations are blocked with `403 Forbidden` via `Origin`/`Referer` verification.
- **Admission & URL Fetch Policy:** Rejects `magnet:` links, `private=0` `.torrent` files, `blocked_trackers`, strict-whitelist trackers, and private/loopback/CGNAT/link-local SSRF targets across both initial URLs and up to 5 HTTP 3xx redirect hops.
- **Path Containment & `setPreferences` Hardening:** `savepath` and `setLocation` must remain inside `[daemon].download_roots` (zero `..` traversal or symlink escapes). `POST /api/v2/app/setPreferences` refuses `dht: true`, `pex: true`, or `lsd: true` with `403 Forbidden`.
- **`SafeHardlink` Protection:** `POST /api/v2/torrents/delete` with `deleteFiles=true` maps strictly to `DeletePolicy::SafeHardlink`, preserving hardlinked media library and `cross-seed` sibling inodes (`nlink > 1`).

---

## Security & Private-Tracker Compliance

`monarr-bt` is engineered so private-tracker rules are **enforced by construction**, not polite defaults:

1. **Compile-Time Zero Public Discovery:** `bt-public-discovery` is excluded (`PUBLIC_DISCOVERY_COMPILED == false`). BEP-5 DHT, BEP-9 magnets, BEP-11 PEX, BEP-14 LSD, BEP-19 WebSeeds, and private-swarm BEP-10 extensions are absent or hard-dropped (`bep10_private_drops`).
2. **Strict Private-Tracker State Machine:** Pre-flight announce planning (`TrackerSession::plan_announce`), single `event=completed` (`left == 0` after `sync_data()`), constant 8-hex `key`, interval/min-interval enforcement, parked BEP-27 `stopped` queue flushed before any new `started`, outage-safe dormant handling, and bounded parallel shutdown `event=stopped&numwant=0`.
3. **SSRF, VPN Kill-Switch & Secret Redaction:** `net_guard` blocks loopback/RFC1918/CGNAT/link-local/NAT64/6to4/Teredo/multicast and ports `< 1024`; `[bt].bind_interface` binds sockets fail-closed (`SO_BINDTODEVICE`/`IP_BOUND_IF`); `[bt].proxy_url` (`socks5://` / `socks5h://`) forces TCP-only tunneling and blocks UDP/uTP/port-mapping; passkeys and tokens are stripped from logs, errors, telemetry, and MCP payloads.
4. **Hardlink Copy-on-Write & Crash Atomicity:** Before writing any block, `break_hardlink_cow()` clones files with `nlink > 1` (`reflink` or `O_NOFOLLOW` copy + `sync_data` + atomic `rename`) so library hardlinks are never mutated. Resume state, `.torrent` files, and `dials_learned.json` are written atomically at `0600` inside `0700` directories.
5. **SQLite `EXCLUSIVE` WAL Integrity:** `monarr-bt.db` sets `PRAGMA locking_mode = EXCLUSIVE` (preventing `-shm` creation on network/NAS mounts) and `PRAGMA synchronous = FULL` with graceful WAL truncation on shutdown.

Read the full specification and verification results in [docs/TRACKER_COMPLIANCE.md](docs/TRACKER_COMPLIANCE.md) and our vulnerability policy in [SECURITY.md](SECURITY.md).

---

## Supply-Chain Verification

Every tagged release (`v*`) publishes reproducible archives (`x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl`, `aarch64-apple-darwin`), CycloneDX SBOMs (`*.cdx.json`), `cargo-tree` lock records, SLSA build provenance attestations, and Cosign keyless signatures:

```bash
# 1. Verify SHA-256 checksums
sha256sum -c SHA256SUMS.txt

# 2. Verify Cosign OIDC signature on SHA256SUMS.txt
cosign verify-blob --bundle SHA256SUMS.txt.sigstore.json \
  --certificate-identity-regexp "^https://github.com/getmonarr/monarrbt/" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  SHA256SUMS.txt

# 3. Verify GitHub SLSA build provenance & SBOM attestations
gh attestation verify monarr-bt-v0.1.0-x86_64-unknown-linux-musl.tar.gz --repo getmonarr/monarrbt

# 4. Verify multi-arch OCI container image signature
cosign verify \
  --certificate-identity-regexp "^https://github.com/getmonarr/monarrbt/" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  ghcr.io/getmonarr/monarrbt:v0.1.0
```

---

## Documentation & Community

| Document | Description |
|---|---|
| [docs/TRACKER_COMPLIANCE.md](docs/TRACKER_COMPLIANCE.md) | Private-tracker staff whitelisting dossier, BEP matrix, announce state machine, & upgrade runbook |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System topology, 10-crate workspace map, security/storage pipelines, 54-dial RL controller, & O(1) shutdown |
| [docs/MCP_GUIDE.md](docs/MCP_GUIDE.md) | Standalone MCP transport setup, 41/28 tool inventory, two-phase confirm, Prometheus `/metrics`, & `/api/v1/*` |
| [docs/MCP_AND_API_AGENT_GUIDE.md](docs/MCP_AND_API_AGENT_GUIDE.md) | Embedded `monarr://agent-guide` security constitution & operational handbook |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Docker, systemd, VPN/SOCKS5 kill-switch, `--qbit` `*arr` integration, full TOML reference, & backup/upgrade |
| [deploy/monarr-bt.example.toml](deploy/monarr-bt.example.toml) | Annotated standalone configuration reference |
| [deploy/monarr-bt.service](deploy/monarr-bt.service) | Hardened systemd service unit (`256M` memory cap, `UMask=0077`) |
| [CHANGELOG.md](CHANGELOG.md) | Release history and changelog |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Development workflow, non-negotiable compliance invariants, & tracker whitelist process |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant v2.1 |
| [SECURITY.md](SECURITY.md) | Vulnerability disclosure policy and security architecture summary |
| [BOUNTY.md](BOUNTY.md) | **\$1,000** 45-day capped proportional ETH bounty pool (`2026-12-07`–`2027-01-21 UTC`, `1–10` shares, up to \$25–\$250/bug) |
| [docs/BOUNTY_RUBRIC.md](docs/BOUNTY_RUBRIC.md) | Strict 100-point AI-gradable bounty triage rubric & JSON schema |
| [LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE) | Dual-licensed under MIT OR Apache-2.0 |
