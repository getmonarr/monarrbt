# Bug Bounty Policy (`monarr-bt`)

`monarr-bt` maintains a tiered, cryptocurrency-funded bug bounty program to reward independent researchers who uncover **real, reproducible functional, reliability, security, and private-tracker compliance defects**.

> [!IMPORTANT]
> **Simple fixes are appreciated, not paid.** Typo corrections, documentation wording improvements, formatting tweaks, Clippy/style nits, and cosmetic PRs are always welcome via [CONTRIBUTING.md](CONTRIBUTING.md) and credited in [CHANGELOG.md](CHANGELOG.md), but **bounties start at \$25 in ETH for reproducible non-trivial bugs** and exclude simple cleanups.
>
> **Maintainer Final Authority:** Automated AI triage using [docs/BOUNTY_RUBRIC.md](docs/BOUNTY_RUBRIC.md) produces a structured recommendation only. The project maintainer (`@getmonarr`) holds **100% final, sole discretion** over eligibility, severity grading, score overrides, duplicate resolution, payout approval, and settlement network selection.

---

## Reward Tiers (Paid in Ether / ETH)

All payouts are denominated in **USD spot value at the time of payout** and settled in **Ether (`ETH`)**. To prevent gas fees from eroding lower tiers, `@getmonarr` supports payout via **Ethereum Mainnet** or an agreed low-fee Ethereum L2 (**Base**, **Arbitrum**, or **Optimism**).

| Tier | Priority | Payout (ETH equiv.) | Qualifying Scope & Representative Examples |
|---|---|---|---|
| **Tier 1** | **Low** | **\$25** | Reproducible, non-trivial functional bugs (not typos or lints): real CLI flag regressions, MCP tool schema/response bugs breaking automation, `--qbit` `/api/v2/*` compatibility defects breaking Sonarr/Radarr/`cross-seed`, or false-green `monarr-bt doctor` compliance checks. |
| **Tier 2** | **Medium** | **\$75** | Reliability, DoS, state-integrity, or tracker-protocol manners flaws: daemon panics/crashes on malformed peer/tracker/config input, resume-file corruption (`0600` atomic persistence bugs), SQLite `EXCLUSIVE` lock stalls wedging control planes, or tracker announce defects (violating `min_interval`, dropping `event=stopped&numwant=0` on clean `SIGTERM`, double `event=completed`). |
| **Tier 3** | **High** | **\$150** | Boundary & data-safety bypasses: bypassing `net_guard` SSRF restrictions to probe LAN/RFC1918/metadata endpoints, `download_roots` path-traversal escape, `SafeHardlink` deletion bugs unlinking `nlink > 1` media siblings (or piece-writes mutating hardlinks without `break_hardlink_cow`), bypassing `[mcp]` two-phase `confirm_token` or untrusted-data fencing, or bypassing `/mcp` or `/api/v2/*` authentication, rate limiting, or CSRF checks. |
| **Tier 4** | **Critical** | **\$250** | Catastrophic exploitation or **Private-Tracker Catastrophe**: Remote Code Execution (RCE), arbitrary host file overwrite/deletion outside `download_roots`, full remote unauthenticated daemon takeover, OR proving a default release build (`PUBLIC_DISCOVERY_COMPILED == false`) leaks a private torrent's `info_hash`/passkey over DHT/PEX/LSD/BEP-9/WebSeeds/external DNS, admits a `private=0` torrent/magnet under `require_private_torrents = true`, bypasses `use_default_strict_whitelist = true`, spoofs compile-time wire identity (`Monarr/X.Y.Z` / `-MNxxxx-`), or fabricates tracker byte counters. |

---

## What Pays \$0 (Out of Scope / Exclusions)

The following submissions are ineligible for ETH payouts regardless of polish:

1. **Simple Fixes & Polish:** Typos, grammar fixes, documentation tweaks, code formatting, Clippy/compiler lint cleanups, and minor refactors without an underlying bug.
2. **Non-Reproducible or Theoretical Claims:** Reports without a deterministic proof of concept (failing `cargo test`, minimal replay script, HTTP trace, or PCAP) against an unmodified release binary or `main`.
3. **Automated Scanner Noise:** Raw output from AI scanners, fuzzing templates without triage, `cargo-audit` / dependency alerts lacking a reachable exploit path in `monarr-bt`, or known `deny.toml` tracked advisories without a new bypass.
4. **Already Disclosed or Duplicate Reports:** Issues already known, publicly posted, fixed on `main`, or reported earlier by another researcher (**first valid reproducible submission wins**).
5. **Explicitly Disabled / Non-Default Opt-In Deviations:** Behavior arising only after building explicitly with `--features bt-public-discovery` (except bugs defeating the fail-closed startup interlock itself) or intentionally disabling security controls in config (`ssrf_mitigation = false`, non-loopback weak custom edits, etc.).
6. **Out-of-Scope Targets:** Third-party private trackers, user infrastructure, social engineering, phishing, physical access, or self-DoS (`kill -9` on own local daemon).

---

## How to Submit & AI Triage Workflow

### 1. Choose the Correct Channel
- **Security, privacy, SSRF, auth, or BEP-27 tracker-isolation bugs (Tier 2–4 & any security-sensitive Tier 1):**
  Submit **privately** via [GitHub Private Security Advisories](https://github.com/getmonarr/monarrbt/security/advisories/new). **Opening a public issue for an unpatched security or tracker-leak flaw disqualifies the submission.**
- **Non-security functional or compatibility bugs:**
  Submit via the structured [Bounty Submission Form](.github/ISSUE_TEMPLATE/bounty_submission.yml).

### 2. Required Evidence & Privacy Hygiene
- Include exact `monarr-bt --version` (or Docker image digest), redacted TOML configuration, root-cause file/line pointers if known, and a minimal deterministic reproducer.
- **Never share real tracker passkeys, bearer tokens, passwords, private `.torrent` files, or personal/PII data.** Use synthetic `.torrent` fixtures or the local lab ([scripts/bt_interop_lab/](scripts/bt_interop_lab/run_interop.sh)).
- **Do not post wallet addresses in public issues or PRs.** Payout wallet coordination happens privately only after approval.

### 3. Evaluation & Payout Lifecycle
1. **AI Rubric Assessment:** Every valid report is scored objectively against [docs/BOUNTY_RUBRIC.md](docs/BOUNTY_RUBRIC.md) (`0–100` across Impact, Exploitability, Blast Radius, and Proof Quality, subject to mandatory binary gates and hard impact ceilings).
2. **Maintainer Review & Final Decision:** `@getmonarr` reviews both the underlying reproduction and the AI scorecard, then confirms, adjusts, or declines the recommended tier.
3. **Fix Verification & Settlement:** Payouts are sent in **ETH** (mainnet or agreed Ethereum L2) after the fix is merged and verified on `main` (or included in a patched release for security advisories), and the researcher provides a valid non-sanctioned payout address privately.

---

## Safe Harbor & Legal Terms

- Good-faith security research conducted strictly against local test instances, [scripts/bt_interop_lab/](scripts/bt_interop_lab/docker-compose.yml), or your own isolated test infrastructure in accordance with this policy is authorized and welcomed.
- Never target real private trackers, third-party users, or live production infrastructure you do not own.
- Recipients are solely responsible for any local tax reporting obligations associated with bounty payouts. Payouts cannot be made where prohibited by applicable sanctions or law.
- `@getmonarr` may modify, pause, or update bounty tiers and [docs/BOUNTY_RUBRIC.md](docs/BOUNTY_RUBRIC.md) at any time for future submissions.
