# Contributing to `monarr-bt`

Thank you for contributing to `monarr-bt`. Because private BitTorrent trackers enforce strict protocol, ratio, and client-identity rules, **correctness and tracker compliance take precedence over feature velocity**. Every pull request must preserve the invariants below.

---

## Development Setup

`monarr-bt` targets **Rust 1.88+** (pinned in `rust-toolchain.toml` with `clippy` and `rustfmt`).

### Essential Workspace Commands

```bash
# 1. Check formatting and zero-warning Clippy lints
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo clippy --locked -p monarr-bt --all-features --all-targets -- -D warnings

# 2. Run full workspace test suite (default private-only features)
cargo test --locked --workspace

# 3. Run the 4-gate private-tracker release & swarm conformance suites
cargo test --locked -p monarr-bt --test private_tracker_release_gate
cargo test --locked -p monarr-bt --test swarm_conformance

# 4. Verify benchmark-only public discovery quarantine tests
cargo test --locked -p monarr-bt --features bt-public-discovery --lib policy

# 5. Verify dependency policy and zero-bloat feature quarantine
cargo deny --manifest-path bin/monarr-bt/Cargo.toml --locked check
cargo tree --locked -p monarr-bt-cli -e features | grep -E "bt-public-discovery|openssl-sys" && exit 1 || true

# 6. Run live 3-client Docker interop + PCAP zero-leak verification (requires Docker)
bash scripts/bt_interop_lab/run_interop.sh
```

---

## Non-Negotiable Tracker-Compliance & Safety Invariants

Pull requests violating any of the following invariants will be rejected:

1. **Zero `unsafe` Code:** The workspace enforces `[workspace.lints.rust] unsafe_code = "forbid"`. Never introduce `unsafe` blocks or C/OpenSSL FFI bindings (`openssl-sys` is banned in `deny.toml`).
2. **Compile-Time Public Discovery Quarantine:** `bt-public-discovery` must remain excluded from `default = []` in `crates/monarr-bt/Cargo.toml` and `bin/monarr-bt/Cargo.toml`. `PUBLIC_DISCOVERY_COMPILED` must always be `false` in release binaries, and `check_public_discovery_quarantine()` must continue blocking all private, strict-whitelist, or passkey-bearing torrents whenever `bt-public-discovery` is compiled in for benchmarks.
3. **Immutable Honest Wire Identity:** `ENGINE_WIRE_UA` (`Monarr/M.m.p`) and `-MN<M><m><pp>-` are derived at compile time from `CARGO_PKG_VERSION` in `crates/monarr-bt/src/policy.rs`. Never add config options or flags that spoof `-qB...`, `-TR...`, `-UT...`, or arbitrary User-Agents.
4. **BEP-27 & Strict-Whitelist Enforcement:**
   - Never honor `allow_private_override` on `private=1` torrents.
   - Never drop or bypass `STRICT_WHITELIST_TRACKER_DOMAINS` (`broadcasthe.net`, `landof.tv`, `passthepopcorn.me`) or `use_default_strict_whitelist = true` by default.
   - Never allow runtime `monarr_config_patch` calls to weaken `require_private_torrents`, `use_default_strict_whitelist`, `blocked_trackers`, `approved_private_trackers`, `private_tracker_mode`, `mcp.read_only`, `mcp.require_explicit_confirm_for_destructive`, or `[qbit]` boundary settings.
5. **Announce Accounting & Graceful Shutdown:**
   - `session_downloaded` increments only after full piece SHA-1 verification and verified disk write.
   - `session_uploaded` increments only after `writer.flush().await` succeeds on outgoing piece frames.
   - `event=completed` must never be sent with `left > 0` (partial-file downloads) or on pre-verified seeds, and must fire at most once after `sync_data()`.
   - Graceful shutdown must continue flushing `event=stopped&numwant=0` and `parked_stops` before exit.
6. **Hardlink CoW, Symlink Safety & Secret Redaction:**
   - Never mutate a file with `nlink > 1` in place (`break_hardlink_cow()` must clone first).
   - Never open or preallocate paths without `ensure_no_symlink_escape()` and `O_NOFOLLOW`.
   - Never expose passkeys, `auth_token`, `[qbit].password`, or embedded URL credentials in logs, errors, `/metrics`, or MCP payloads.
7. **Fail-Closed Auth & Two-Phase Confirm:** Keep `--qbit` disabled by default and non-anonymous when enabled; keep `confirm_token` enforcement intact for destructive MCP actions.

See [docs/TRACKER_COMPLIANCE.md](docs/TRACKER_COMPLIANCE.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for architectural details.

---

## Pull Request Guidelines

- **Keep changes focused:** Include unit or integration tests proving any new invariant, parser, or protocol edge case.
- **No private or local artifacts:** Never commit `.torrent` files containing real passkeys, personal paths, credentials, or internal planning docs. CI enforces Gitleaks and tracked-path privacy guards on every PR.
- **Documentation & Embedded Resources:** If you modify CLI flags, config keys, HTTP endpoints, or MCP tools, update [README.md](README.md), [docs/MCP_GUIDE.md](docs/MCP_GUIDE.md), [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md), or [docs/MCP_AND_API_AGENT_GUIDE.md](docs/MCP_AND_API_AGENT_GUIDE.md) (which is compiled into the binary via `include_str!`) in the same PR.
- **Changelog:** Add a concise entry under `[Unreleased]` in [CHANGELOG.md](CHANGELOG.md) for user-visible changes.

---

## Private Tracker Whitelisting Workflow

`monarr-bt` maintains a strict-whitelist interlock (`STRICT_WHITELIST_TRACKER_DOMAINS`) so unwhitelisted builds never contact high-scrutiny trackers accidentally.

1. **Before submitting `monarr-bt` to tracker staff for review:**
   - Pin the exact release tag (`vM.m.p`) and compiled identity (`Monarr/M.m.p` / `-MN<M><m><pp>-`).
   - Collect the verification packet from the GitHub Release and local test run:
     - [docs/TRACKER_COMPLIANCE.md](docs/TRACKER_COMPLIANCE.md)
     - `SHA256SUMS.txt`, `SHA256SUMS.txt.sigstore.json`, and `monarr-bt-vM.m.p-*.cdx.json`
     - `cargo-tree-*.txt` proving zero `bt-public-discovery`
     - Output of `cargo test -p monarr-bt --test private_tracker_release_gate` and `bash scripts/bt_interop_lab/run_interop.sh`
2. **After staff approval:**
   - **Per-node configuration:** Operators with verified approval can add the specific approved domain to `[bt].approved_private_trackers` in `monarr-bt.toml` (only exact domain matches or explicit subdomains are exempted; approving a subdomain never exempts its parent domain).
   - **Repository whitelisting record:** Open a **Tracker Whitelist Update** issue using `.github/ISSUE_TEMPLATE/tracker_whitelist.yml` with the tracker name, approved version/identity range, and public verification link/evidence so maintainers can review and track Tier 2 / Tier 3 readiness.

---

## Security Issues & Code of Conduct

- **Do not open public issues for security vulnerabilities.** Follow [SECURITY.md](SECURITY.md) to report privately via GitHub Security Advisories.
- All participation is governed by our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
