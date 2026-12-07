# Bug Bounty Policy (`monarr-bt`)

`monarr-bt` runs a **hard-capped proportional ETH bug bounty pool** to reward independent researchers who uncover **real, reproducible functional, reliability, security, and private-tracker compliance defects**.

> [!IMPORTANT]
> **Simple fixes are appreciated, not paid.** Typo corrections, documentation wording improvements, formatting tweaks, Clippy/style nits, and cosmetic PRs are always welcome via [CONTRIBUTING.md](CONTRIBUTING.md) and credited in [CHANGELOG.md](CHANGELOG.md), but **bounties exclude simple cleanups**.
>
> **Maintainer Final Authority:** Automated AI triage using [docs/BOUNTY_RUBRIC.md](docs/BOUNTY_RUBRIC.md) produces a structured recommendation only. The project maintainer (`@getmonarr`) holds **100% final, sole discretion** over eligibility, severity grading, share assignment, duplicate resolution, payout approval, and settlement network selection.

---

## Active Launch Pool: `v0.1.0` (45-Day Epoch)

| Parameter | Value |
|---|---|
| **Pool Cap (Total Epoch Maximum)** | **\$1,000 USD** equivalent in Ether (`ETH`) — hard ceiling across the entire window |
| **Window Duration** | **45 days** |
| **Opens** | **2026-12-07 00:00 UTC** |
| **Closes** | **2027-01-21 23:59 UTC** *(reports received after close apply to the next announced epoch, if renewed)* |
| **Settlement Asset & Networks** | **Ether (`ETH`)** at payout-time USD spot value on **Ethereum Mainnet** or an agreed L2 (**Base**, **Arbitrum**, or **Optimism**) |

---

## Tier Weights & Per-Bug Maximum Caps

Each approved submission earns **pool shares** according to its verified severity tier (capped individually at `$25` per share so a single minor bug can never drain the pool):

| Tier | Priority | Share Weight | Max Per-Bug Cap | Qualifying Scope & Representative Examples |
|---|---|---|---|---|
| **Tier 1** | **Low** | **1 share** | **\$25** | Reproducible, non-trivial functional bugs (not typos or lints): real CLI flag regressions, MCP tool schema/response bugs breaking automation, `--qbit` `/api/v2/*` compatibility defects breaking Sonarr/Radarr/`cross-seed`, or false-green `monarr-bt doctor` compliance checks. |
| **Tier 2** | **Medium** | **3 shares** | **\$75** | Reliability, DoS, state-integrity, or tracker-protocol manners flaws: daemon panics/crashes on malformed peer/tracker/config input, resume-file corruption (`0600` atomic persistence bugs), SQLite `EXCLUSIVE` lock stalls wedging control planes, or tracker announce defects (violating `min_interval`, dropping `event=stopped&numwant=0` on clean `SIGTERM`, double `event=completed`). |
| **Tier 3** | **High** | **6 shares** | **\$150** | Boundary & data-safety bypasses: bypassing `net_guard` SSRF restrictions to probe LAN/RFC1918/metadata endpoints, `download_roots` path-traversal escape, `SafeHardlink` deletion bugs unlinking `nlink > 1` media siblings (or piece-writes mutating hardlinks without `break_hardlink_cow`), bypassing `[mcp]` two-phase `confirm_token` or untrusted-data fencing, or bypassing `/mcp` or `/api/v2/*` auth, rate limiting, or CSRF checks. |
| **Tier 4** | **Critical** | **10 shares** | **\$250** | Catastrophic exploitation or **Private-Tracker Catastrophe**: Remote Code Execution (RCE), arbitrary host file overwrite/deletion outside `download_roots`, full remote unauthenticated daemon takeover, OR proving a default release build (`PUBLIC_DISCOVERY_COMPILED == false`) leaks a private torrent's `info_hash`/passkey over DHT/PEX/LSD/BEP-9/WebSeeds/external DNS, admits a `private=0` torrent/magnet under `require_private_torrents = true`, bypasses `use_default_strict_whitelist = true`, spoofs compile-time wire identity (`Monarr/X.Y.Z` / `-MNxxxx-`), or fabricates tracker byte counters. |

### Capped Proportional Payout Formula

After the **45-day window** closes on **2027-01-21 23:59 UTC**, sum the approved shares ($S = \sum \text{shares}_i$) across all eligible submissions received during the window (`40` total shares at full face value equals **\$1,000**):

- **If $S \le 40$ shares (Under-Subscribed):**
  Every approved submission pays its full per-bug cap (`$25 × shares_i` → **\$25 / \$75 / \$150 / \$250**). Unused pool balance remains with `@getmonarr` (and may roll over into future epochs).
- **If $S > 40$ shares (Over-Subscribed):**
  The **\$1,000** pool is split strictly proportionally by shares so total disbursement never exceeds **\$1,000**:
  $$\text{per\_share} = \frac{\$1{,}000}{S}, \qquad \text{payout}_i = \text{per\_share} \times \text{shares}_i$$
  *Example:* If `S = 80` total shares are approved (`2 ×` over-subscribed), each share is worth **\$12.50**: Tier 4 (`10` shares) pays **\$125**, Tier 3 (`6` shares) pays **\$75**, Tier 2 (`3` shares) pays **\$37.50**, and Tier 1 (`1` share) pays **\$12.50** (sum = **\$1,000.00**).

---

## What Pays \$0 (Out of Scope / Exclusions)

The following submissions earn **0 shares (\$0)** regardless of polish:

1. **Simple Fixes & Polish:** Typos, grammar fixes, documentation tweaks, code formatting, Clippy/compiler lint cleanups, and minor refactors without an underlying bug.
2. **Non-Reproducible or Theoretical Claims:** Reports without a deterministic proof of concept (failing `cargo test`, minimal replay script, HTTP trace, or PCAP) against an unmodified release binary or `main`.
3. **Automated Scanner Noise:** Raw output from AI scanners, fuzzing templates without triage, `cargo-audit` / dependency alerts lacking a reachable exploit path in `monarr-bt`, or known `deny.toml` tracked advisories without a new bypass.
4. **Already Disclosed or Duplicate Reports:** Issues already known, publicly posted, fixed on `main`, or reported earlier by another researcher (**first valid reproducible submission wins**).
5. **Explicitly Disabled / Non-Default Opt-In Deviations:** Behavior arising only after building explicitly with `--features bt-public-discovery` (except bugs defeating the fail-closed startup interlock itself) or intentionally disabling security controls in config (`ssrf_mitigation = false`, non-loopback weak custom edits, etc.).
6. **Out-of-Scope Targets:** Third-party private trackers, user infrastructure, social engineering, phishing, physical access, or self-DoS (`kill -9` on own local daemon).

---

## How to Submit & Epoch Settlement Lifecycle

### 1. Choose the Correct Channel
- **Security, privacy, SSRF, auth, or BEP-27 tracker-isolation bugs (Tier 2–4 & any security-sensitive Tier 1):**
  Submit **privately** via [GitHub Private Security Advisories](https://github.com/getmonarr/monarrbt/security/advisories/new). **Opening a public issue for an unpatched security or tracker-leak flaw disqualifies the submission.**
- **Non-security functional or compatibility bugs:**
  Submit via the structured [Bounty Submission Form](.github/ISSUE_TEMPLATE/bounty_submission.yml).

### 2. Required Evidence & Privacy Hygiene
- Include exact `monarr-bt --version` (or Docker image digest), redacted TOML configuration, root-cause file/line pointers if known, and a minimal deterministic reproducer.
- **Never share real tracker passkeys, bearer tokens, passwords, private `.torrent` files, or personal/PII data.** Use synthetic `.torrent` fixtures or the local lab ([scripts/bt_interop_lab/](scripts/bt_interop_lab/run_interop.sh)).
- **Do not post wallet addresses in public issues or PRs.** Payout wallet coordination happens privately only after epoch tallying and approval.

### 3. Evaluation & End-of-Window Settlement
1. **Continuous AI Rubric Triage:** Every valid report submitted between **2026-12-07** and **2027-01-21 UTC** is graded against [docs/BOUNTY_RUBRIC.md](docs/BOUNTY_RUBRIC.md) and assigned provisional shares (`1`, `3`, `6`, or `10`) upon `@getmonarr`'s approval.
2. **45-Day Window Close & Share Tally (`2027-01-21 23:59 UTC`):** Within **14 days** of window close (after approved fixes are merged/verified on `main`), `@getmonarr` finalizes the total share count $S$ and per-share USD value `min($25, $1,000 / S)`.
3. **ETH Settlement:** Each researcher privately supplies a non-sanctioned Ethereum Mainnet or agreed L2 address (**Base**, **Arbitrum**, or **Optimism**) and receives their ETH payout at spot rate.

---

## Safe Harbor & Legal Terms

- Good-faith security research conducted strictly against local test instances, [scripts/bt_interop_lab/](scripts/bt_interop_lab/docker-compose.yml), or your own isolated test infrastructure in accordance with this policy is authorized and welcomed.
- Never target real private trackers, third-party users, or live production infrastructure you do not own.
- Recipients are solely responsible for any local tax reporting obligations associated with bounty payouts. Payouts cannot be made where prohibited by applicable sanctions or law.
- `@getmonarr` may adjust pool size, extend/close future epochs, or update [docs/BOUNTY_RUBRIC.md](docs/BOUNTY_RUBRIC.md) for subsequent windows (changes never retroactively reduce shares already finally approved within the active window beyond the documented `$1,000` proportional pool cap).
