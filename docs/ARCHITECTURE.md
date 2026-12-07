# `monarr-bt` Architecture

`monarr-bt` is a standalone, single-binary private-tracker BitTorrent daemon and Model Context Protocol (MCP) control plane compiled with `#![forbid(unsafe_code)]`, `panic = "abort"`, and pure-Rust TLS/cryptography (`rustls` + `ring`).

For wire-protocol guarantees and BEP compliance matrices, see [TRACKER_COMPLIANCE.md](TRACKER_COMPLIANCE.md). For deployment topologies, see [DEPLOYMENT.md](DEPLOYMENT.md).

---

## System Topology

```mermaid
flowchart TD
    MCP_CLIENT["MCP Client (Claude Desktop / Cursor / Agent)"] -->|"HTTP POST /mcp (Bearer)"| HTTP_ROUTER
    MCP_CLIENT -->|"stdio JSON-RPC 2.0"| CLI_MCP["monarr-bt mcp (--connect or embedded)"]
    CLI_MCP -->|"HTTP bridge (--connect)"| HTTP_ROUTER
    ARR_CLIENT["Sonarr / Radarr / cross-seed"] -->|"Optional /api/v2/* (--qbit)"| QBIT_ROUTER
    OPS_CLI["CLI (status / doctor / add) / Prometheus"] -->|"HTTP Bearer /healthz /metrics /api/v1/*"| HTTP_ROUTER

    subgraph DAEMON["monarr-bt Process (Single Static Binary, 0600/0700)"]
        HTTP_ROUTER["Axum HTTP Router (bin/monarr-bt/src/http.rs)"] -->|"JSON-RPC 2.0 (<= 2 MiB, depth <= 32)"| MCP_SRV["McpServer (monarr-mcp)"]
        QBIT_ROUTER["QbitCompatRouter (monarr-qbit-compat)"] -->|"CSRF + Auth + SSRF + SafeHardlink"| CTRL_PLANE
        HTTP_ROUTER -->|"When [qbit].enabled = true"| QBIT_ROUTER
        MCP_SRV -->|"Toolsets + 2-Phase confirm_token + Fencing"| CTRL_PLANE["StandaloneBtControlPlane"]
        CLI_MCP -->|"Embedded mode"| CTRL_PLANE

        CTRL_PLANE -->|"Private=1 + Strict Whitelist + Containment"| BT_ENG["NativeBtEngine (monarr-bt)"]
        CTRL_PLANE -->|"PRAGMA locking_mode = EXCLUSIVE"| SQLITE_DB["monarr-bt.db (monarr-db)"]

        BT_ENG -->|"5s Causal Loop + 5% Canary"| RL_CTRL["BtTuningController + 54 Atomic Dials + UCB1 RL"]
        BT_ENG -->|"SSRF Guard + bind_interface + socks5h"| NET_GUARD["TrackerSession + SwarmCoordinator (TCP / uTP / MSE)"]
        BT_ENG -->|"nlink > 1 CoW + O_NOFOLLOW"| STORAGE_IO["DiskIoEngine + FileHandlePool (monarr-storage)"]
        BT_ENG -->|"0600 Atomic JSON + .torrent"| RESUME_DIR["bt-resume/ + telemetry.jsonl"]
    end

    NET_GUARD -->|"HTTPS / UDP Trackers (-MN0100-)"| TRACKERS["Private Trackers"]
    NET_GUARD -->|"BEP-3 / BEP-6 / MSE Peers"| PEERS["Private Swarm Peers"]
    STORAGE_IO -->|"Verified Pieces (SHA-1) + CoW"| DOWNLOADS["download_roots/"]
```

---

## 10-Crate Workspace Map

The repository is scoped strictly to the 10 crates required for the standalone `monarr-bt` daemon, excluding all web UI, media-library, Plex, LiveTV, email, and YouTube crates:

| Crate | Path | Responsibility |
|---|---|---|
| **`monarr-bt-cli`** | `bin/monarr-bt` | Binary entrypoint (`monarr-bt`), CLI (`init`, `verify-config`, `serve`, `mcp`, `status`, `doctor`, `add`), TOML validation (`StandaloneBtConfig`), `StandaloneBtControlPlane`, Axum HTTP server (`/healthz`, `/metrics`, `/mcp`, `/api/v1/*`), and `StandaloneQbitBackend`/`StandaloneQbitBridge` |
| **`monarr-bt`** | `crates/monarr-bt` | Pure-Rust BitTorrent engine: `NativeBtEngine`, `SwarmPolicy`, `TrackerSession`, `SwarmCoordinator`, `PiecePicker` + EFT preemption, `DiskIoEngine` + `break_hardlink_cow`, `BtTuningDials` (54 dials), `BtTuningController`, `ContextualDialBandit` (UCB1), uTP, MSE/PE, `net_guard`, `portmap`, and `resume` |
| **`monarr-qbit-compat`** | `crates/monarr-qbit-compat` | Decoupled qBittorrent WebAPI v2.11.2 (`v5.0.0`) Axum router (`QbitCompatBackend`, `QbitCompatBridge`), constant-time SHA-256 secret checks, session/lockout throttle, `Origin`/`Referer` CSRF guard, SSRF-validated redirect fetcher, `sync/maindata` delta store, and `DeletePolicy::SafeHardlink` mapping |
| **`monarr-mcp`** | `crates/monarr-mcp` | MCP JSON-RPC 2.0 server (`2024-11-05`), `MAX_MCP_MESSAGE_BYTES` (2 MiB) and `MAX_MCP_JSON_DEPTH` (32) bounds, toolset policy gating, two-phase `confirm_token` engine (300s TTL), `untrusted_external_data` sanitization/fencing, 7 `monarr://*` resources, and 4 prompts |
| **`monarr-core`** | `crates/monarr-core` | Shared domain types (`TransferInfo`, `TransferState`, `DeletePolicy`, `ModuleId`), `MonarrError`, `EventBus`, `SecretString` (`zeroize`), `redact_url_secrets` / `redact_embedded_urls`, passkey extraction, and config schemas (`BtNativeConfig`, `McpConfig`) |
| **`monarr-db`** | `crates/monarr-db` | Embedded `rusqlite` SQLite persistence (`monarr-bt.db`), schema migrations (`0001`–`0031`), `PRAGMA locking_mode = EXCLUSIVE`, `PRAGMA synchronous = FULL`, KV store (`bt:blocklist:*`), and MCP audit log |
| **`monarr-kernel`** | `crates/monarr-kernel` | `ControlPlane` trait boundary, `ModuleRegistry` lifecycle/cancellation coordinator, `ContainerMemoryBudget` cgroup v1/v2 detection, `SharedAdmissionController`, and SSRF-validated HTTP pool primitives |
| **`monarr-metainfo`** | `crates/monarr-metainfo` | Strict bencode parser (`bencode.rs`), BEP-3 / BEP-27 / BEP-47 / BEP-52 `.torrent` metainfo parsing (`MAX_TORRENT_BYTES`), and SHA-256 Merkle verification helpers (`merkle.rs`) |
| **`monarr-storage`** | `crates/monarr-storage` | Filesystem inspection (`FileIdentity`: `dev`, `ino`, `nlink`), hardlink/reflink import primitives, disk free-space probing (`rustix::fs::statvfs`), and orphan/recycle-bin exclusions |
| **`monarr-scoring`** | `crates/monarr-scoring` | Release parsing, TRaSH quality profile evaluation, and scoring engine linked by `monarr-mcp` for `monarr_scoring_explain` (excluded at runtime by default `[mcp].toolsets = ["core", "bt", "transfers"]`) |

---

## Security & Isolation Architecture

### 1. Compile-Time Zero Public Discovery
`crates/monarr-bt/Cargo.toml` defines `default = []` with `bt-public-discovery = []` strictly opt-in for isolated benchmarks. In all standard builds (`--no-default-features`), `monarr_bt::PUBLIC_DISCOVERY_COMPILED` evaluates to `false`:
- `public_discovery` submodules (`dht`, `lsd`, `metadata_exchange`, `pex`, `webseed`) are excluded at compile time via `#[cfg(feature = "bt-public-discovery")]`.
- `StandaloneBtConfig::validate()`, `cmd_init()`, and `build_router()` / `/healthz` actively verify `!PUBLIC_DISCOVERY_COMPILED` and fail closed otherwise.
- Even when compiled with `bt-public-discovery` for benchmarks, `check_public_discovery_quarantine()` blocks any torrent with `private=1`, a strict-whitelist domain, or passkey query/path tokens.

### 2. Three-Layer Admission & Policy Gates
Every `.torrent` payload entering via CLI (`monarr-bt add`), MCP (`monarr_transfer_add`), or `--qbit` (`/api/v2/torrents/add`) passes through:
1. **Private-Only Admission (`check_private_only_admission`):** Rejects `magnet:` URIs and `.torrent` files missing `info.private == 1` when `[daemon].require_private_torrents = true`.
2. **Blocklist & Strict-Whitelist Interlock (`check_tracker_and_daemon_url_policy`, `check_tracker_policy`):** Blocks `[daemon].blocked_trackers`, `[bt].blocked_trackers`, and `STRICT_WHITELIST_TRACKER_DOMAINS` (`broadcasthe.net`, `landof.tv`, `passthepopcorn.me`) using trailing-dot-trimmed, case-insensitive subdomain matching unless explicitly listed in `[bt].approved_private_trackers`.
3. **Immutable Wire Identity (`compiled_wire_identity`):** Derives `(Monarr/M.m.p, -MN<M><m><pp>-)` from `CARGO_PKG_VERSION`. Third-party `user_agent` or `peer_id_prefix` values fail closed at parse/startup; runtime `monarr_config_patch` rejects attempts to weaken security settings, modify `approved_private_trackers`, alter `[qbit]` boundary config, or spoof identity.

### 3. Network Guard & VPN Kill-Switches
- **SSRF Mitigation (`ssrf_mitigation = true`):** `net_guard` and `SsrfSafeTorrentResolver` block loopback, RFC1918 private, link-local, CGNAT (`100.64.0.0/10`), NAT64, 6to4, Teredo, documentation, multicast, unspecified, `.localhost`/`.local` hostnames, and ports `< 1024`.
- **Interface Binding (`bind_interface`):** Binds TCP listeners, outbound peer sockets, uTP UDP sockets, and tracker HTTP clients directly to the specified interface (`SO_BINDTODEVICE` on Linux, `IP_BOUND_IF` on macOS). Missing or down interfaces fail closed and auto-disable port mapping.
- **SOCKS5 Proxy (`proxy_url`):** Routes TCP HTTP(S) tracker announces and outbound peer dials through `socks5://` / `socks5h://` while hard-blocking UDP trackers, uTP, port mapping, and dual-stack BEP-7 IP hints.

### 4. Authentication & HTTP Hardening
- **Fail-Closed Non-Loopback Bind:** `StandaloneBtConfig::validate()` refuses non-loopback `[daemon].http_bind` addresses unless `[mcp].auth_token` is at least `16` non-whitespace characters (and `[qbit]` requires a `>= 16`-char password/token when enabled).
- **Security Headers (`security_headers_middleware`):** Every HTTP response carries `Cache-Control: private, no-store`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Cross-Origin-Resource-Policy: same-origin`, and `Referrer-Policy: no-referrer`.
- **Constant-Time Verification:** Bearer tokens (`constant_time_eq_bytes`) and `--qbit` credentials (`constant_time_secret_eq` over SHA-256 digests via `ring::constant_time`) avoid early-exit timing side channels.

---

## Storage, Hardlinks & SQLite Architecture

### Hardlink Copy-on-Write (`storage_io.rs`)
Private-tracker setups frequently cross-seed or hardlink completed files into media libraries (`nlink > 1`). Before opening any file for writing, `FileHandlePool::get_or_open_with_canon` inspects `nlink`:
1. If `nlink > 1` (`path_is_hardlinked` / `file_is_hardlinked`), `break_hardlink_cow()` clones the file to a `.monarr-cow-*` sibling using `reflink_copy::reflink` (CoW on Btrfs/XFS/APFS) or an `O_NOFOLLOW` byte copy + `sync_data()`.
2. It atomically `rename()`s the clone over the target path and `fsync`s the parent directory.
3. Sibling hardlinks in libraries or other cross-seeded torrents keep their original inode and remain untouched.

### Containment & Crash Atomicity
- **Path Containment:** `validate_and_resolve_transfer_location()` blocks `..` components, NUL/control bytes, and symlink escapes outside `[daemon].download_roots`. `ensure_no_symlink_escape()` validates every open, read, write, preallocation, and `sync_data()` call; opens use `O_NOFOLLOW`.
- **Preallocation (`PreallocationMode`):** Supports `Sparse` (default, CoW-optimal), `Fallocate` (with `ENOTSUP` fallback), and `Auto` (extents on ext4/XFS, sparse on ZFS/Btrfs).
- **Crash-Atomic Resume (`resume.rs`):** Compact state (`bt-resume/state/{hash}.json`, schema version `1`), `.torrent` files (`bt-resume/torrents/{hash}.torrent`), and rename manifests (`bt-resume/renames/{hash}.json`) are written via `O_CREAT | O_EXCL | O_NOFOLLOW` at `0600`, `sync_data()`, atomic `rename()`, and directory `fsync()`. Corrupt files are quarantined to `*.corrupt` on boot rather than blocking healthy torrents.
- **SQLite `EXCLUSIVE` WAL (`monarr-db`):** `monarr-bt.db` opens inside `0700` `data_dir` with `PRAGMA locking_mode = EXCLUSIVE` (before WAL activation, preventing `-shm` creation on NAS/FUSE filesystems) and `PRAGMA synchronous = FULL`, truncating the WAL on clean shutdown (`checkpoint_truncate`).

---

## Adaptive Engine, 54 Atomic Dials & Container Memory Envelope

### Container Cgroup Memory Budget (`ContainerMemoryBudget`)
At startup, `monarr-kernel` inspects Linux `/sys/fs/cgroup/memory.max` (v2) or `/sys/fs/cgroup/memory/memory.limit_in_bytes` (v1). When constrained (`<= 384 MiB`, matching the `256 MiB` Docker/systemd target):
- `bt_in_flight_mem_budget_mib`: `32 MiB` (vs `96 MiB` unconstrained)
- `bt_write_queue_max_mib`: `24 MiB` (vs `64 MiB` unconstrained)
- `bt_read_cache_mib`: `8 MiB` (vs `32 MiB` unconstrained)
- `bt_rss_hard_ceiling_mib`: `200 MiB` (vs `512 MiB` unconstrained)

Under `Elevated`, `High`, or `Critical` host/swap pressure, `NativeBtEngine` dynamically throttles disk read-cache limits down to `1 MiB` and clears `piece_buf_pool` allocations on non-downloading entries.

### 54 Atomic Dials, Discounted UCB1 RL & 5% Canary Watchdog
- **54 Live Atomic Dials (`crates/monarr-bt/src/dials.rs`):** Covering discovery/dialing timeouts, swarm hygiene/eviction thresholds, BDP request pipelining, piece picker owner quotas, EFT straggler preemption, endgame fanout, seeding upload slots/choke rotation, and disk write queues.
- **6 Config-Leashed Operational Caps (`CONFIG_LEASHED_DIAL_KEYS`):** `connection_speed_per_sec`, `max_half_open_connections`, `dht_upload_rate_limit_bps`, `peer_turnover_interval_secs`, `max_peers_per_torrent`, and `max_global_peers` are never overwritten by autonomous RL state and enforce `LeashEnvelope` ceilings/floors.
- **48-Dial Contextual Bandit (`bandit.rs`):** Classifies exogenous workload context (`large_fast`, `small_swarm`, `slow_rare`, `seeding`) with 3-tick spatial hysteresis and uses Discounted UCB1 (`gamma = 0.95`) requiring statistical significance (`z = 2.58`) and `>= +2%` relative gain before committing trials (`dials_learned.json` persisted atomically at `0600`).
- **5% Canary Watchdog (`controller.rs`):** Manual dial mutations via `monarr_bt_dials_tune` run under a time-bounded canary lease (`15..=900s`, default `120s`) and automatically roll back on `> 5%` goodput/wire-overhead regression or RSS hard-ceiling breach.

---

## O(1) Telemetry & Bounded Graceful Shutdown

Large seeding deployments (1,000–5,000+ torrents) must never stall on per-torrent locks during health ticks or exceed container `stop_grace_period` on shutdown:

1. **O(1)-Lock-Cost Summary Metrics (`NativeBtEngine::engine_summary_metrics`):** Aggregates active/downloading/seeding/paused/queued/errored counts, peer totals, transfer rates, cgroup memory pressure, and global counters purely from per-entry atomics — acquiring **zero** per-torrent `picker`, `tracker`, or `peers` mutexes.
2. **O(1) Periodic & Shutdown Telemetry (`append_summary_telemetry_jsonl`):** Appends compact `BtEngineSummaryTelemetry` lines (`< 4 KiB`) to `bt-resume/telemetry.jsonl` (`0600`) without serializing per-torrent arrays.
3. **Bounded Parallel Shutdown (`flush_stopped_announces`):**
   - `ctrl+c` / `SIGTERM` triggers `ModuleRegistry::shutdown_all(15s)` and `NativeBtEngine::flush_stopped_announces()` (global `8s` budget, `4s` per-entry timeout).
   - Executes `event=stopped&numwant=0` plus queued `parked_stops` concurrently across up to **64** in-flight tracker requests (`JoinSet` + `Semaphore(64)`), so blackholed trackers cannot exhaust `TimeoutStopSec=15` or Docker's `stop_grace_period: 20s`.
   - Flushes dirty-only compact resume states concurrently (`16` workers), drains the security JSONL writer (`2s` timeout), appends the final summary telemetry line, and runs `Database::checkpoint_truncate()` under a `3s` timeout.
