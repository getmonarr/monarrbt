# MCP & HTTP API Integration Guide

`monarr-bt` exposes a standalone Model Context Protocol (MCP `2024-11-05`) JSON-RPC 2.0 control plane alongside Prometheus metrics and operational HTTP diagnostics.

For the embedded security constitution served at `monarr://agent-guide`, see [MCP_AND_API_AGENT_GUIDE.md](MCP_AND_API_AGENT_GUIDE.md).

---

## Transport Modes

`monarr-bt` supports three ways to connect MCP clients cleanly:

### 1. Streamable HTTP (`POST /mcp`) — Multi-Client & Remote Ready

When running `monarr-bt serve`, the HTTP listener (default `127.0.0.1:8790`) serves MCP JSON-RPC 2.0 at `[mcp].http_path` (default `/mcp`, with `/mcp` always routed).

- **Authentication:** `Authorization: Bearer <token>` matching `[mcp].auth_token` (required when `[mcp].auth_token` is configured; mandatory `>= 16` chars for non-loopback `[daemon].http_bind`).
- **Headers & Limits:** Requires `Content-Type: application/json` (`415 Unsupported Media Type` otherwise), payload `<= 2 MiB` (`MAX_MCP_MESSAGE_BYTES`, `413 Payload Too Large` otherwise), and JSON nesting depth `<= 32` (`MAX_MCP_JSON_DEPTH`). JSON-RPC notifications return `202 Accepted`.

Example `mcp_config.json` (Cursor, Windsurf, or HTTP MCP clients):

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

### 2. Stdio-to-HTTP Bridge (`monarr-bt mcp --connect`) — Recommended for Claude Desktop

Because `monarr-bt.db` opens with `PRAGMA locking_mode = EXCLUSIVE`, two separate engine processes cannot share the SQLite database simultaneously. When `monarr-bt serve` is running, use `--connect` to bridge newline-delimited `stdio` JSON-RPC 2.0 to the daemon's HTTP `/mcp` endpoint:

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

**Token & URL resolution for `mcp --connect`:**
- `--connect <URL>` can also be supplied via `MONARR_BT_URL`. If the URL has no path (e.g., `http://127.0.0.1:8790`), `monarr-bt` resolves the path from `[mcp].http_path` in `--config` (falling back to `/mcp`).
- The bearer token is read from `MONARR_BT_TOKEN` first, or `[mcp].auth_token` in `--config`. Loopback requests automatically bypass HTTP proxy environment variables (`no_proxy()`).

### 3. Standalone Embedded Stdio (`monarr-bt mcp`) — Single-Process Mode

When `monarr-bt serve` is **not** running, `monarr-bt mcp` boots the BitTorrent engine and MCP server directly in-process over `stdin`/`stdout` (requires `[mcp].enable_stdio = true`):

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

> **Tip:** Run `monarr-bt init --dir ./monarr-bt-data` to generate your `0600` config with a random 64-hex-character bearer token and print all three ready-to-paste `mcp_config.json` snippets automatically.

---

## Security Guardrails

| Control | Config Key | Default | Behavior |
|---|---|---|---|
| **Least-Privilege Toolsets** | `[mcp].toolsets` | `["core", "bt", "transfers"]` | Restricts `tools/list` and `tools/call` server-side; out-of-policy calls return `TOOLSET_DISABLED` (`isError: true`) |
| **Read-Only Lock** | `[mcp].read_only` | `false` | When `true`, all mutating tools fail closed with `POLICY_BLOCKED` and record an audit row |
| **Two-Phase Confirmation** | `[mcp].require_explicit_confirm_for_destructive` | `true` | Destructive tools (`monarr_transfer_control` `remove`, `monarr_config_patch`, `monarr_bt_peers_ban`, `monarr_bt_strict_mode` `enabled=false`) return a dry-run preview + single-use 32-hex `confirm_token` (300s TTL, bound to `"{tool}:{action_desc}"`, max 256 pending) before executing |
| **Untrusted-Data Fencing** | `[mcp].fence_untrusted_data` | `true` | Strips bidi/control characters and tags external payloads (torrent names, tracker messages) with `untrusted_external_data: true` and `UNTRUSTED_TEXT_BANNER` |
| **Secret Redaction** | Built-in | Always on | `redact_json_secrets` and `redact_embedded_urls` redact `[mcp].auth_token`, `[qbit].password`, `?passkey=`, `?torrent_pass=`, `?authkey=`, `?pid=`, `?key=`, and hex/token URL segments |
| **Immutable Policy Patching** | Built-in | Always on | `monarr_config_patch` refuses weakening `read_only`, `require_explicit_confirm_for_destructive`, `require_private_torrents`, `use_default_strict_whitelist`, `blocked_trackers`, `approved_private_trackers`, `private_tracker_mode`, wire identity, or `[qbit]` auth boundaries |

---

## Toolset & Tool Inventory

`monarr-mcp` defines **152** tools across **10** toolsets (`core`, `bt`, `transfers`, `media`, `guardian`, `ecosystem`, `horizon`, `livetv`, `email`, `youtube`). Standalone `monarr-bt` defaults `[mcp].toolsets = ["core", "bt", "transfers"]`, exposing **41** tools in `tools/list`:
- **28 active standalone tools** implemented directly by `StandaloneBtControlPlane`.
- **13 full-Monarr tools** (`monarr_arr_discover`, `monarr_arr_port`, `monarr_transition_*`, `monarr_transfer_bind`, `monarr_transfer_migrate`, `monarr_queue_hygiene`, `monarr_queue_list`, `monarr_blocklist_list`) that remain visible in the `core`/`bt`/`transfers` schemas and return `MODULE_NOT_COMPILED` / `ModuleUnavailable` because full-Monarr media/`*arr`/external-client crates are omitted from `monarr-bt`.

### Active Standalone Tools (28)

#### `core` (5 active / 13 in toolset)

| Tool | Mode | Purpose |
|---|---|---|
| `monarr_status` | Read-only | Runtime health, version, compiled/running module counts, `db_journal_mode`, uptime, torrent counts, and listen port |
| `monarr_modules_list` | Read-only | List compiled standalone modules (`bt-native`, `mcp`) and runtime state |
| `monarr_module_toggle` | Mutating | Enable or disable `bt-native` or `mcp` at runtime (`module`, `enabled`) |
| `monarr_config_get` | Read-only | Return effective `StandaloneBtConfig` JSON with secrets and `[qbit].password` redacted |
| `monarr_config_patch` | **2-Phase Confirm** | Apply a JSON merge-patch preserving `[REDACTED]` secrets; fails closed on policy weakening |

#### `bt` (18 active / 20 in toolset)

| Tool | Mode | Purpose |
|---|---|---|
| `monarr_transfer_inspect` | Read-only | Inspect detailed transfer metadata, paginated files (`files_limit`, `files_offset`), and peers (`peers_limit`) |
| `monarr_transfer_tune` | Mutating / **2-Phase** | Update category, tags, speed/ratio/seed limits, `force_start`, `super_seeding`, `sequential_download`, `first_last_piece_prio`, `file_ids`+`priority`; setting `location` (contained in `download_roots`) or `trackers` requires `confirm_token` |
| `monarr_transfer_limits` | Read / Mutate | Read or set global `download_limit_bps`, `upload_limit_bps`, and `alt_speed_enabled` |
| `monarr_transfer_route` | Read / Mutate | Inspect routing status (`native_bt` active; non-native backends return `MODULE_NOT_COMPILED`) |
| `monarr_bt_telemetry` | Read-only | Engine telemetry, counters, RSS/disk cache metrics, compliance audit, optional paginated torrents (`include_torrents`, `hash`, `state`, `limit`, `offset`) and `include_security_events` |
| `monarr_bt_telemetry_windows` | Read-only | Inspect the 60-window causal delta ring buffer, regime classifications, bottleneck hints, canary state, and dial controller decisions |
| `monarr_bt_diagnose` | Read-only | Structured engine bottleneck analysis across dialing, disk pressure, in-flight RAM, picker scans, waste, and protocol errors |
| `monarr_bt_dials_get` | Read-only | Inspect all **54** atomic dials (48 RL-tunable + 6 config-leashed caps), `LeashEnvelope`, Discounted UCB1 Q-tables, and reward EMA (`include_specs=true` for full `DialSpec` descriptors) |
| `monarr_bt_dials_tune` | Mutating | Apply a bounded dial `patch` under a canary lease (`canary_ttl_secs` 15..=900, default 120) or toggle `auto_tune_enabled` |
| `monarr_bt_dials_canary` | Mutating | `commit` or `rollback` the active dial canary experiment |
| `monarr_bt_rl_control` | Read / Mutate | Manage the 48-dial Discounted UCB1 RL bandit (`status`, `set_enabled`, `reset_context`, `reset_all` across `large_fast`, `small_swarm`, `slow_rare`, `seeding`) |
| `monarr_bt_strict_mode` | Mutating / **2-Phase** | Inspect/toggle runtime strict mode (`enabled=false` requires `confirm_token` and fails closed when `[bt].private_tracker_mode = "always_strict"`) |
| `monarr_transfer_reannounce` | Mutating | Trigger tracker reannounce for `info_hash` (respecting tracker `min interval`) |
| `monarr_transfer_pieces` | Read-only | Run-length-encoded (RLE) piece state runs and counts (`have`, `downloading`, `missing`, `total`) |
| `monarr_bt_peers_ban` | **2-Phase Confirm** | Ban one or more peer IPs or `IP:port` endpoints (`peers`) |
| `monarr_bt_banned_ips` | Read-only | View banned IP count, rejected connection totals, `corrupt_auto_bans`, and recent ban events |
| `monarr_transfer_queue_priority` | Mutating | Adjust queue order (`top`, `bottom`, `up`, `down`) for `info_hash` |
| `monarr_bt_categories_tags` | Read-only | List configured categories (with save/download paths) and tags |

#### `transfers` (5 active / 8 in toolset)

| Tool | Mode | Purpose |
|---|---|---|
| `monarr_transfers_list` | Read-only | List transfers with filtering (`q`, `state`, `category`, `tag`, `backend`), pagination (`limit` max 250, `offset`), and compact projection (`include_files=false` default) |
| `monarr_transfer_add` | Mutating | Add a base64-encoded `private=1` `.torrent` (`torrent_base64`, optional `category`, `paused`, `tracker_hint`); rejects magnets and `private=0` when `require_private_torrents = true` |
| `monarr_transfer_control` | Mutating / **2-Phase** | `pause`, `resume`, `recheck`, or `remove` a transfer; `remove` requires `confirm_token` and defaults `delete_policy` to `safe_hardlink` (`torrent_only` / `force_delete` also supported) |
| `monarr_diagnose_transfer` | Read-only | Match by `query` (hash or name substring) and report live transfer state + `TorrentDiagnosis` stall attribution |
| `monarr_transfer_blocklist` | **2-Phase Confirm** | Record an `info_hash` in the `bt:blocklist:<hash>` KV store (`reason`) so re-adding fails closed |

---

## Built-In MCP Resources (`resources/read`)

All **7** MCP resources operate cleanly in standalone `monarr-bt`:

| URI | MIME Type | Contents |
|---|---|---|
| `monarr://agent-guide` | `text/markdown` | Embedded agent security constitution and operational guide ([MCP_AND_API_AGENT_GUIDE.md](MCP_AND_API_AGENT_GUIDE.md)) |
| `monarr://status` | `application/json` | Live `status_json()` health, module state, uptime, and transfer summary |
| `monarr://config` | `application/json` | Redacted active configuration |
| `monarr://bt/telemetry` | `application/json` | Live peer, piece, wire, disk, and compliance telemetry (fenced as untrusted) |
| `monarr://bt/dials` | `application/json` | Live state of all 54 atomic dials, 6 config-leashed caps, reward EMA, and RL Q-tables |
| `monarr://bt/diagnose` | `application/json` | Structured bottleneck diagnosis across dialing, disk, RAM, picker, and waste (fenced) |
| `monarr://transfers` | `application/json` | Active transfers snapshot with secrets redacted (fenced) |

## Built-In Prompts (`prompts/get`)

| Prompt | Arguments | Purpose |
|---|---|---|
| `agent_security_and_ops` | `goal` (optional) | Security checklist, untrusted-data handling, confirmation workflow, and private-tracker safety |
| `diagnose_bt_performance` | `focus` (optional) | Bottleneck diagnosis sequence (`monarr_bt_diagnose` -> `monarr_bt_telemetry_windows` -> `monarr_bt_dials_get`) |
| `tune_seedbox_dials` | `context` (optional) | Inspect 48-dial contextual bandit RL state, seeding upload dials, and 6 config-leashed caps |
| `audit_hnr_safety` | `tracker` (optional) | Private-tracker compliance audit workflow (`monarr_bt_telemetry` + full-Monarr Guardian tools when running full Monarr) |

---

## HTTP Operational & Prometheus Endpoints

In addition to `POST /mcp`, `monarr-bt serve` exposes:

| Method & Path | Auth | Purpose |
|---|---|---|
| `GET /healthz` | None | Unauthenticated container/systemd health probe (`200 OK` / `503 Service Unavailable`) returning `status`, `service`, `uptime_secs`, `active_torrents`, `public_discovery_compiled`, `db_ok`, `engine_ok`, `sampled_at` |
| `GET /metrics` | Bearer | Prometheus exposition (`text/plain; version=0.0.4; charset=utf-8`) |
| `GET /api/v1/status` | Bearer | Detailed status JSON including `wire_user_agent`, `wire_peer_id_prefix`, `strict_whitelist_enabled`, `approved_private_trackers`, `mcp_toolsets`, `mcp_read_only`, `http_bind`, `auth_configured`, and `qbit_compat` state |
| `GET /api/v1/doctor` | Bearer | 10-point live security, SQLite, disk, wire-identity, and compliance self-diagnosis (`ok`, `status`, `checks`) |

### `GET /api/v1/doctor` Checks
1. `compile_time_zero_discovery` (`!PUBLIC_DISCOVERY_COMPILED`)
2. `private_only_policy` (`require_private_torrents`, `AlwaysStrict`, `!dht_socket_running`)
3. `http_auth_boundary` (loopback or `[mcp].auth_token >= 16` chars)
4. `sqlite_wal` (`PRAGMA journal_mode` = `wal` and `PRAGMA quick_check` = `ok`)
5. `bt_listener` (TCP/uTP listener active + port)
6. `disk_space` (free GiB vs `[bt].min_free_disk_gib`)
7. `bt_compliance_diagnosis` (`compliance_ok` from `NativeBtEngine::diagnose()`)
8. `config_file_permissions` (Unix mode `& 0o077 == 0`, i.e., `0600`)
9. `qbit_compat_boundary` (disabled cleanly or strong auth configured)
10. `wire_identity` (runtime `Monarr/0.1.0` / `-MN0100-` matches compiled identity)

### Prometheus Metrics (`GET /metrics`)
- `monarr_bt_up`, `monarr_bt_public_discovery_compiled`, `monarr_bt_uptime_seconds`
- `monarr_bt_listener_running`, `monarr_bt_strict_private_mode_active`, `monarr_bt_dht_socket_running`
- `monarr_bt_active_torrents`, `monarr_bt_downloading_torrents`, `monarr_bt_seeding_torrents`, `monarr_bt_paused_torrents`, `monarr_bt_queued_torrents`, `monarr_bt_error_torrents`
- `monarr_bt_connected_peers`, `monarr_bt_download_rate_bytes_per_sec`, `monarr_bt_upload_rate_bytes_per_sec`
- `monarr_bt_banned_ips`, `monarr_bt_announces_total`, `monarr_bt_announces_failed`, `monarr_bt_ssrf_blocks`, `monarr_bt_strict_whitelist_blocks`
- `monarr_bt_http_requests_total`, `monarr_bt_mcp_requests_total`

---

## CLI Reference

| Command | Key Flags / Env | Description |
|---|---|---|
| `monarr-bt init` | `--dir` (`./monarr-bt-data`), `--force`, `--qbit`, `--qbit-url-base` | Create `0700` data/downloads/resume dirs, atomic `0600` `monarr-bt.toml` with 64-hex token, print MCP & `--qbit` snippets |
| `monarr-bt verify-config` | `-c/--config` (`monarr-bt.toml`, `MONARR_BT_CONFIG`) | Validate TOML schema, network/auth boundaries, and wire identity; print redacted JSON |
| `monarr-bt serve` | `-c/--config`, `--qbit`, `--no-qbit` | Run the BitTorrent + HTTP MCP (+ optional `/api/v2/*`) daemon |
| `monarr-bt mcp` | `-c/--config`, `--connect` (`MONARR_BT_URL`), token via `MONARR_BT_TOKEN` or `--config` | Run MCP JSON-RPC 2.0 over `stdio` (HTTP bridge via `--connect`, or embedded engine) |
| `monarr-bt status` | `-c/--config`, `--url` (`MONARR_BT_URL`) | Query `GET /api/v1/status` on a running daemon |
| `monarr-bt doctor` | `-c/--config`, `--url` (`MONARR_BT_URL`) | Query `GET /api/v1/doctor` and exit non-zero if `ok != true` |
| `monarr-bt add <file>` | `<torrent_file>`, `-c/--config`, `--url`, `--category`, `--paused` | Submit a `private=1` `.torrent` file over HTTP `POST /mcp` (`monarr_transfer_add`) |
