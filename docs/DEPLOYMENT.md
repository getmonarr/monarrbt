# Deployment & Operations Guide

This guide covers deploying `monarr-bt` safely in containers, on bare-metal Linux (`systemd`), behind TLS reverse proxies, over VPN/SOCKS5 tunnels, and alongside `*arr` automation via the optional `--qbit` WebAPI v2 shim.

---

## Security & Filesystem Prerequisites

`monarr-bt` enforces strict permissions and path boundaries:
- Keep `monarr-bt.toml` at mode **`0600`** (`owner read/write only`) because `[mcp].auth_token` and `[qbit].password` are bearer secrets (`monarr-bt doctor` flags permissive config modes as `warn`).
- `[daemon].data_dir` and `[bt].resume_dir` are enforced at **`0700`**; existing `[bt].download_dir` permissions (such as `0755` shared media volumes) are preserved so `*arr` apps and media servers can hardlink or read completed downloads.
- `monarr-bt.db` opens with `PRAGMA locking_mode = EXCLUSIVE` and `PRAGMA synchronous = FULL`, preventing `-shm` lockfiles and guaranteeing single-writer integrity.

---

## 1. Docker & Docker Compose Deployment

The repository includes a multi-stage static Alpine [Dockerfile](../Dockerfile) (`rust:1.88-alpine` builder -> `alpine:3.21` runtime with `tini`, non-root user `1000:1000`) and a hardened [docker-compose.yml](../docker-compose.yml).

### Container Hardening Defaults
- `user: "1000:1000"`, `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]`
- `read_only: true` root filesystem with `/tmp` mounted `noexec,nosuid,size=16m`
- `mem_limit: 256m`, `memswap_limit: 256m` paired with mimalloc eager decommit (`MIMALLOC_PURGE_DELAY=0`, `MIMALLOC_PURGE_DECOMMITS=1`, `MIMALLOC_ARENA_EAGER_COMMIT=0`)
- `stop_grace_period: 20s` so `flush_stopped_announces()` completes `event=stopped&numwant=0` within Docker's stop window
- HTTP port bound to `127.0.0.1:8790` by default (never expose unproxied plaintext HTTP on `0.0.0.0` without TLS)

### Setup Steps

```bash
mkdir -p config/data config/bt-resume downloads
chmod 0700 config config/data config/bt-resume

# Generate initial config (add --qbit if integrating Sonarr/Radarr/cross-seed)
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD/config:/config" \
  ghcr.io/getmonarr/monarrbt:v0.1.0 init --dir /config

# Inside containers, bind HTTP to 0.0.0.0:8790 (Docker port mapping restricts host exposure to 127.0.0.1)
# and point data_dir/download_dir/resume_dir to /config/data, /downloads, and /config/bt-resume.
```

Example container `monarr-bt.toml` paths (see [deploy/monarr-bt.example.toml](../deploy/monarr-bt.example.toml) for all options):

```toml
[daemon]
data_dir = "/config/data"
download_roots = ["/downloads"]
http_bind = "0.0.0.0:8790"
log_format = "json"
require_private_torrents = true

[bt]
listen_addr = "0.0.0.0:6881"
download_dir = "/downloads"
resume_dir = "/config/bt-resume"
```

Start and verify:

```bash
# During 0.1.x pre-releases, pass :v0.1.0 (or add --build for local Dockerfile)
MONARR_BT_IMAGE=ghcr.io/getmonarr/monarrbt:v0.1.0 docker compose up -d
docker compose exec monarr-bt /usr/local/bin/monarr-bt doctor --config /config/monarr-bt.toml
```

> **Note:** On NAS hosts with a shared download root used by Sonarr/Radarr/Plex, keep `/downloads` on the **same underlying filesystem/volume** as your media library so hardlinks (`nlink > 1`) work with zero extra disk usage (`break_hardlink_cow()` protects shared inodes automatically if a piece ever needs rewriting).

---

## 2. Bare-Metal Linux (`systemd`)

Use the hardened unit in [deploy/monarr-bt.service](../deploy/monarr-bt.service):

```bash
# 1. Install verified static musl binary
sudo install -m 0755 monarr-bt /usr/local/bin/monarr-bt

# 2. Create dedicated system user and directories
sudo useradd --system --no-create-home --shell /usr/sbin/nologin monarr-bt
sudo install -d -o monarr-bt -g monarr-bt -m 0750 /etc/monarr-bt
sudo install -d -o monarr-bt -g monarr-bt -m 0700 /var/lib/monarr-bt
sudo install -d -o monarr-bt -g monarr-bt -m 0755 /srv/downloads

# 3. Initialize config and install unit
sudo -u monarr-bt /usr/local/bin/monarr-bt init --dir /var/lib/monarr-bt
sudo mv /var/lib/monarr-bt/monarr-bt.toml /etc/monarr-bt/monarr-bt.toml
sudo chmod 0600 /etc/monarr-bt/monarr-bt.toml
# Update download_roots and [bt].download_dir in /etc/monarr-bt/monarr-bt.toml to /srv/downloads

sudo cp deploy/monarr-bt.service /etc/systemd/system/monarr-bt.service
sudo systemctl daemon-reload
sudo systemctl enable --now monarr-bt
sudo -u monarr-bt /usr/local/bin/monarr-bt doctor --config /etc/monarr-bt/monarr-bt.toml
```

The unit applies `UMask=0077`, `TimeoutStopSec=15`, `MemoryMax=256M`, `MemoryHigh=224M`, `ProtectSystem=strict`, `MemoryDenyWriteExecute=yes`, `CapabilityBoundingSet=`, and restricts `ReadWritePaths` to `/var/lib/monarr-bt /srv/downloads`.

---

## 3. Reverse Proxy & Remote Access (TLS)

`monarr-bt` intentionally serves plain HTTP on loopback (`127.0.0.1:8790`). If you expose `/mcp`, `/api/v1/*`, `/metrics`, or `--qbit` `/api/v2/*` beyond loopback:

1. **Always terminate TLS in front of `monarr-bt`** (Nginx, Caddy, or Traefik) and keep `http_bind = "127.0.0.1:8790"` on bare-metal hosts (or host-loopback mapped in Docker).
2. If binding `[daemon].http_bind` directly to a non-loopback interface, `StandaloneBtConfig::validate()` requires `[mcp].auth_token >= 16` non-whitespace chars (and a `>= 16`-char `[qbit].password` or fallback token if `[qbit].enabled = true`).
3. Forward `X-Forwarded-Proto: https` (or set `[qbit].cookie_secure = true`) so `--qbit` session cookies (`SID`) automatically include the `Secure` attribute.

Example Caddy block:

```caddyfile
bt.example.internal {
    reverse_proxy 127.0.0.1:8790 {
        header_up X-Forwarded-Proto https
    }
}
```

---

## 4. VPN Interface Binding & SOCKS5 Proxy

Configure fail-closed traffic isolation inside `[bt]` in `monarr-bt.toml`:

### Option A: VPN Network Interface Kill-Switch (`bind_interface`)
```toml
[bt]
bind_interface = "wg0"
enable_port_mapping = false
```
- Binds every BitTorrent TCP listener/peer socket, uTP UDP socket, and tracker HTTP client directly to `wg0` via `SO_BINDTODEVICE` (Linux) or `IP_BOUND_IF` (macOS).
- If `wg0` is absent or down, connections fail closed rather than leaking traffic onto the default route. Port mapping (UPnP/NAT-PMP) is automatically disabled.

### Option B: SOCKS5h Proxy (`proxy_url`)
```toml
[bt]
proxy_url = "socks5h://127.0.0.1:1080"
```
- Routes all HTTP(S) tracker announces and outbound peer TCP connections through the SOCKS5/SOCKS5h proxy (`socks5h://` keeps DNS resolution remote).
- Fail-closed blocks UDP trackers, uTP (`enable_utp` overridden off at transport), port mapping, and dual-stack BEP-7 `&ipv4=`/`&ipv6=` hints to prevent UDP/IP leaks.

---

## 5. Optional `--qbit` WebAPI v2 (`*arr` & `cross-seed`)

`[qbit]` is disabled by default (`enabled = false`). Enable it with `monarr-bt init --qbit [--qbit-url-base /qbit]` or `monarr-bt serve --qbit`.

### Dedicated Credential Isolation
- Set a separate `[qbit].password` in `monarr-bt.toml` so Sonarr, Radarr, and `cross-seed` cannot authenticate against `/mcp`, `/metrics`, or `/api/v1/*` (which only accept `[mcp].auth_token`).
- If `[qbit].password` is omitted or empty, `[qbit]` falls back to `[mcp].auth_token`. Leaving both empty fails closed at startup.
- `[qbit].url_base` must be `""` or start with `/` (no `//`, `?`, `#`, or whitespace) and cannot collide with `/api/v1`, `/healthz`, `/metrics`, `/mcp`, or `[mcp].http_path`.

### Hardened `/api/v2/*` Compatibility Surface
`monarr-qbit-compat` implements qBittorrent v5.0.0 (`WebAPI 2.11.2`) endpoints across auth, app preferences, `sync/maindata` (RID delta diffing) & `sync/torrentPeers`, global/per-torrent speed limits, categories, tags, file/queue priorities, `renameFile`/`renameFolder`, `export`, and `reannounce`, while enforcing:
- **5-attempt IP login lockout** (`429 Too Many Requests` + `Retry-After: 60`)
- **`Origin` / `Referer` CSRF protection** on cookie-authenticated mutations
- **SSRF & policy validation** on remote `.torrent` URL adds across up to 5 HTTP 3xx redirects
- **`[daemon].download_roots` containment** on `savepath` and `setLocation`
- **403 Forbidden** on `app/setPreferences` attempts to enable `dht`, `pex`, or `lsd`
- **`DeletePolicy::SafeHardlink`** on `torrents/delete` with `deleteFiles=true`

---

## 6. Configuration Reference (`monarr-bt.toml`)

See [deploy/monarr-bt.example.toml](../deploy/monarr-bt.example.toml) for a copy-paste template.

### `[daemon]`

| Key | Default | Description |
|---|---|---|
| `data_dir` | `"./monarr-bt-data"` | Persistent `0700` directory holding `monarr-bt.db` (`EXCLUSIVE` WAL) |
| `download_roots` | `["./monarr-bt-data/downloads"]` | Canonical allowed root directories for `add_transfer`, `set_transfer_location`, and `--qbit` `savepath` |
| `http_bind` | `"127.0.0.1:8790"` | HTTP bind `SocketAddr`; non-loopback requires `[mcp].auth_token >= 16` chars |
| `log_format` | `"pretty"` | Stderr log format: `"pretty"` or `"json"` |
| `require_private_torrents` | `true` | Fail-closed rejection of `magnet:` links and `private=0` `.torrent` payloads |
| `blocked_trackers` | `[]` | Additional tracker domains blocked (case-insensitive, trailing-dot and subdomain safe) |

### `[bt]`

| Key | Default | Description |
|---|---|---|
| `listen_addr` | `"0.0.0.0:6881"` | Incoming BitTorrent TCP/uTP peer listener `SocketAddr` |
| `download_dir` | `"<data_dir>/downloads"` | Default download save directory |
| `resume_dir` | `"<data_dir>/bt-resume"` | `0700` directory for `state/*.json`, `torrents/*.torrent`, `renames/*.json`, `dials_learned.json`, `telemetry.jsonl`, and `security_events.jsonl` |
| `private_tracker_mode` | `"always_strict"` | `"always_strict"` \| `"auto"` \| `"public_allowed"` (with `PUBLIC_DISCOVERY_COMPILED == false`, public discovery remains disabled regardless) |
| `require_private_torrents` | `true` | Mirrors `[daemon].require_private_torrents` when `true` |
| `use_default_strict_whitelist` | `true` | Enforces built-in block on `broadcasthe.net`, `landof.tv`, `passthepopcorn.me` unless explicitly approved |
| `blocked_trackers` | `[]` | Engine-level tracker blocklist (merged with `[daemon].blocked_trackers`) |
| `approved_private_trackers` | `[]` | Exact tracker domains explicitly whitelisted by staff (cannot be patched at runtime) |
| `enable_dht_public`, `enable_pex_public`, `enable_lsd_public`, `enable_webseeds_public` | `false` | Ignored/refused in standalone release builds (compile-time disabled) |
| `announce_timeout_secs` / `shutdown_announce_timeout_secs` | `15` / `5` | Tracker request timeout / shutdown announce cap |
| `ssrf_mitigation` | `true` | Block loopback/RFC1918/CGNAT/link-local/NAT64/multicast and ports `< 1024` |
| `bind_interface` / `proxy_url` | unset | Optional fail-closed interface (`"wg0"`) or `"socks5h://..."` proxy |
| `enable_port_mapping` | `false` | Opt-in UPnP/NAT-PMP (auto-disabled under `bind_interface` or `proxy_url`) |
| `enable_utp` / `max_utp_peers` | `true` / `150` | uTP (BEP-29) peer transport and global uTP peer cap (disabled under `proxy_url`) |
| `encryption_mode` | `"prefer"` | MSE/PE policy: `"prefer"` \| `"require"` \| `"allow"` \| `"disabled"` |
| `announce_dual_stack_ip` / `announce_ipv4` / `announce_ipv6` | `true` / unset / unset | Optional BEP-7 dual-stack hints (auto-suppressed under `proxy_url`) |
| `fsync_on_complete` | `true` | Issue `file.sync_data()` before firing `event=completed` |
| `min_free_disk_gib` | `1.0` | Free disk reserve beyond torrent bytes; auto-pauses active downloads if breached (`<= 0.0` disables) |
| `max_peers_per_torrent` | `50` | Config-leashed per-torrent peer cap |
| `connection_speed_per_sec` / `max_half_open_connections` | `0` / `0` | Config-leashed outbound dial rate and half-open caps (`0` = unlimited) |
| `peer_turnover_interval_secs` / `telemetry_interval_secs` | `5` / `60` | Slow-peer turnover interval and `telemetry.jsonl` snapshot interval |
| `default_share_limits_enabled` | `false` | Enable default ratio/seed-time limits |

### `[mcp]` & `[qbit]`

| Section & Key | Default | Description |
|---|---|---|
| `[mcp].enable_stdio` / `enable_http` | `true` / `true` | Enable embedded `stdio` mode and HTTP `POST /mcp` |
| `[mcp].http_path` | `"/mcp"` | HTTP MCP route path |
| `[mcp].auth_token` | `None` | Bearer token (`init` generates 64 hex chars; mandatory `>= 16` chars for non-loopback) |
| `[mcp].read_only` | `false` | Refuse all mutating MCP tools |
| `[mcp].require_explicit_confirm_for_destructive` | `true` | Enforce two-phase `confirm_token` for destructive MCP tools |
| `[mcp].fence_untrusted_data` | `true` | Fence external strings with `untrusted_external_data: true` |
| `[mcp].toolsets` | `["core", "bt", "transfers"]` | Least-privilege standalone toolset allowlist |
| `[qbit].enabled` | `false` | Enable optional qBittorrent WebAPI v2 compatibility router |
| `[qbit].username` / `password` | `"admin"` / `None` | Credentials (empty `password` falls back to `[mcp].auth_token`; anonymous forbidden) |
| `[qbit].url_base` / `cookie_secure` | `""` / `false` | Optional URL prefix (e.g. `"/qbit"`) and forced `; Secure` cookie flag |

---

## 7. Graceful Upgrades, Backups & Troubleshooting

### Backups
Because `monarr-bt.db` uses `PRAGMA locking_mode = EXCLUSIVE`, **stop `monarr-bt` cleanly before copying database or resume state**:
1. `systemctl stop monarr-bt` or `docker compose stop -t 20 monarr-bt` (wait for `ExitCode == 0`).
2. Back up `/etc/monarr-bt/monarr-bt.toml` (or `/config/monarr-bt.toml`), `monarr-bt.db`, and `bt-resume/` together.
3. Restart the service and run `monarr-bt doctor --config ...`.

### Upgrades (Zero Ghost Peers)
Follow the 4-step **Zero-Ghost-Peer Graceful Upgrade Runbook** in [TRACKER_COMPLIANCE.md](TRACKER_COMPLIANCE.md#8-zero-ghost-peer-graceful-upgrade-runbook) so every active transfer flushes `event=stopped&numwant=0` before the binary or container swaps.

### Troubleshooting Diagnostics
- **Config or startup refusal:** Run `monarr-bt verify-config --config ...` to inspect validation errors and redacted JSON.
- **Live health check:** Run `monarr-bt doctor --config ...` (or inspect `GET /api/v1/doctor`) for SQLite WAL, disk space, listener, config permissions, and wire identity checks.
- **Stalled torrent or security drops:** Inspect `monarr_bt_diagnose` / `monarr_diagnose_transfer` via MCP or check `0600` logs in `bt-resume/security_events.jsonl` and `bt-resume/telemetry.jsonl`.
