# Security Policy

## Reporting a Vulnerability

**Do not open public GitHub issues for security, privacy, SSRF, or BEP-27 tracker-isolation vulnerabilities.**

Please report all suspected vulnerabilities privately using **GitHub Private Security Advisories** for `getmonarr/monarrbt`:

- **Private Security Advisory URL:** https://github.com/getmonarr/monarrbt/security/advisories/new

> **ETH Bug Bounty Pool (`v0.1.0` Launch Epoch):** Verified security, privacy, hardlink-safety, and BEP-27 tracker-isolation vulnerabilities reported privately through this channel between **2026-12-07** and **2027-01-21 UTC** (45-day window) earn `1–10` shares in the **\$1,000 capped proportional ETH pool** (up to **\$25–\$250 per bug**) under [BOUNTY.md](BOUNTY.md), triaged with [docs/BOUNTY_RUBRIC.md](docs/BOUNTY_RUBRIC.md) with final authority held by `@getmonarr`.

### What to Include in a Report

To help us reproduce and triage quickly, please include:

1. **Affected version & wire identity:** Output of `monarr-bt --version` (or the container image tag/digest).
2. **Deployment & network configuration (redacted):** Relevant `[daemon]`, `[bt]`, `[mcp]`, and `[qbit]` options (for example `bind_interface`, `proxy_url`, `ssrf_mitigation`, `http_bind`).
3. **Reproduction steps / proof of concept:** Minimal steps, test `.torrent` structure, or captured HTTP/wire trace showing the issue.
4. **Secret hygiene:** **Never attach live tracker passkeys, bearer tokens, passwords, or private `.torrent` files from real trackers.**

### Coordinated Disclosure SLA

| Milestone | Target Window |
|---|---|
| **Initial acknowledgement** | Within **48 hours** |
| **Triage & severity assessment** | Within **5 business days** |
| **Critical / High remediation** (tracker/IP leak, SSRF, auth bypass, data corruption) | Within **7–14 days** |
| **Medium / Low remediation** | Within **30 days** |
| **Public advisory & release** | Coordinated upon patch release and downstream verification |

---

## Supported Versions

| Version Series | Status | Notes |
|---|---|---|
| **`0.1.x`** | **Supported** | Active Tier 1 pre-release series receiving security, supply-chain, and tracker-compliance fixes. |
| **`< 0.1.0` / unreleased commits** | **Unsupported** | Upgrade to the latest tagged `v0.1.x` release. |

---

## Security & Privacy Architecture

`monarr-bt` is engineered with fail-closed, compile-time, and runtime isolation invariants:

### 1. Memory Safety & Dependency Hygiene (`#![forbid(unsafe_code)]`)

- **Zero `unsafe` code:** `[workspace.lints.rust] unsafe_code = "forbid"` is enforced in root `Cargo.toml` and inherited across every workspace crate (`[lints] workspace = true`). CI verifies both manifest inheritance and source trees on every commit.
- **Pure-Rust TLS & crypto:** Uses `rustls` and `ring` (`openssl-sys` is explicitly denied in `deny.toml` and checked via `cargo tree` in CI), with `panic = "abort"` in release builds.
- **Supply-chain gating:** Every commit runs `cargo deny` (advisories, licenses, bans, sources), `cargo audit`, and `gitleaks` + tracked-path/local-leak scanning.

### 2. Compile-Time Exclusion of Public Discovery (`bt-public-discovery`)

- Release builds compile `monarr-bt` with `default-features = false`, leaving `bt-public-discovery` **compiled out** (`monarr_bt::PUBLIC_DISCOVERY_COMPILED == false`).
- DHT (BEP-5), PEX (BEP-11), LSD (BEP-14), `ut_metadata` magnet exchange (BEP-9), and HTTP WebSeeds (BEP-19) are absent from release binaries.
- `monarr-bt` fails closed at startup (`serve`, `init`, `verify-config`) if compiled with `bt-public-discovery` enabled, and rejects magnet URIs and `private=0` torrents by default (`[daemon].require_private_torrents = true`).
- Strict-whitelist trackers (`broadcasthe.net`, `landof.tv`, `passthepopcorn.me`) are blocked fail-closed by `check_tracker_policy` unless explicitly added to `approved_private_trackers` (`use_default_strict_whitelist = true`).
- Compile-time wire identity (`Monarr/<M>.<m>.<p>` and Peer-ID prefix `-MN<M><m><pp>-`) cannot be spoofed or overridden via configuration.

### 3. Network, Host, API & Storage Boundaries

- **SSRF & VPN kill-switch (`net_guard`):** `ssrf_mitigation = true` blocks loopback, RFC1918, link-local, CGNAT, NAT64, 6to4, Teredo, unspecified, multicast, `.localhost`/`.local`, and privileged ports `< 1024`. `bind_interface` binds sockets fail-closed; `proxy_url` routes TCP HTTP(S) announces and peer connections over SOCKS5/SOCKS5h while blocking UDP trackers, uTP, port mapping, and BEP-7 IP hints.
- **Secret redaction:** `redact_url_secrets()` and `redact_error_urls()` strip passkeys, authkeys, `torrent_pass`, `pid`, userinfo, and token path segments before logging, telemetry, or MCP output.
- **Fail-closed control planes:** Non-loopback `[mcp]` HTTP bindings require an `auth_token` of at least 16 characters; `[mcp].fence_untrusted_data = true` sanitizes untrusted torrent/tracker strings and enforces two-phase `confirm_token` for destructive calls. The optional `[qbit]` `/api/v2/*` shim is disabled by default and enforces authenticated sessions, login rate-limiting, `Origin`/`Referer` CSRF validation, `download_roots` containment, and `DeletePolicy::SafeHardlink`.
- **Filesystem & crash atomicity:** Resume state (`0600`) and directories (`0700`) use `O_CREAT | O_EXCL | O_NOFOLLOW`, `sync_data()`, and atomic `rename()`. Every open/read/write checks `ensure_no_symlink_escape()` and breaks hardlinks (`nlink > 1`) copy-on-write (`break_hardlink_cow`) before mutation.

---

## Verifying Official Releases (SLSA, Cosign & SBOM)

Every tagged release (`v*`) from `https://github.com/getmonarr/monarrbt` ships verifiable supply-chain provenance, CycloneDX SBOMs (`*.cdx.json`), locked `cargo-tree` dependency records (`cargo-tree-*.txt`), and Sigstore keyless signatures:

1. **Verify SHA-256 checksums and Sigstore blob bundle:**

   ```bash
   sha256sum -c SHA256SUMS.txt
   cosign verify-blob \
     --bundle SHA256SUMS.txt.sigstore.json \
     --certificate-identity-regexp "^https://github.com/getmonarr/monarrbt/" \
     --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
     SHA256SUMS.txt
   ```

2. **Verify GitHub SLSA build provenance & CycloneDX SBOM attestation for release archives:**

   ```bash
   gh attestation verify monarr-bt-v0.1.0-x86_64-unknown-linux-musl.tar.gz \
     --repo getmonarr/monarrbt
   ```

3. **Verify multi-arch OCI container image signatures & provenance (`ghcr.io/getmonarr/monarrbt`):**

   ```bash
   cosign verify \
     --certificate-identity-regexp "^https://github.com/getmonarr/monarrbt/" \
     --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
     ghcr.io/getmonarr/monarrbt:v0.1.0

   gh attestation verify oci://ghcr.io/getmonarr/monarrbt:v0.1.0 \
     --repo getmonarr/monarrbt
   ```
