# AI-Gradable Bug Bounty Rubric (`monarr-bt`)

This document defines the **deterministic, machine-gradable scoring standard** used to triage [BOUNTY.md](../BOUNTY.md) submissions for `monarr-bt`. Both contributors and AI triage agents can pre-score any report against this specification; **all final payout and tier decisions belong solely to `@getmonarr`**.

---

## 1. Mandatory Binary Pass/Fail Gates (`G1`–`G4`)

Before assigning any numeric points, verify **all four gates**. If **any** gate is `FAIL`, halt scoring immediately: `total_score = 0`, `recommended_tier = "NON_BOUNTY"`, `recommended_usd = 0`.

| Gate ID | Name | Pass Condition (`PASS`) | Fail Condition (`FAIL` → \$0) |
|---|---|---|---|
| `G1_REPRODUCIBLE` | Reproducible Proof | Concrete deterministic repro (`cargo test`, HTTP/MCP curl sequence, CLI commands, or PCAP) reproducing the bug on an unmodified release build or `main`. | No reproducer, "works only in theory", irreproducible rumor, or requires user source patches that introduce the bug. |
| `G2_IN_SCOPE_NON_TRIVIAL` | In-Scope & Non-Trivial | Real functional, reliability, security, or tracker-compliance defect inside supported `monarr-bt` code (`bin/monarr-bt` + workspace crates). | Simple fix (typo, docs tweak, formatting, Clippy lint, minor refactor), unverified scanner/LLM output, out-of-scope target, or unexploitable advisory. |
| `G3_ORIGINAL` | First Original Report | First valid reproducible submission for this distinct root cause. | Duplicate of an earlier advisory/issue, already fixed on `main`, or already known/documented behavior. |
| `G4_SAFE_DISCLOSURE` | Safe & Redacted Disclosure | Security/privacy/tracker-isolation bugs reported via [GitHub Private Security Advisories](https://github.com/getmonarr/monarrbt/security/advisories/new); non-security bugs via public issue form; zero leaked passkeys/tokens/PII. | Public 0-day drop for an unpatched security/isolation vulnerability, or testing against third-party live trackers. |

---

## 2. Anchored 100-Point Scoring Matrix

Score each passed submission across four orthogonal dimensions (`0–100` total):

### A. Core Invariant Impact (`core_invariant_impact`, 0–40 points)

| Band | Score | Criteria |
|---|---|---|
| **Catastrophic** | **36–40** | RCE; arbitrary host file write/delete outside `download_roots`; full unauthenticated remote takeover; or **Private-Tracker Catastrophe** (default binary leaking `info_hash`/passkey to DHT/PEX/LSD/BEP-9/WebSeeds/external DNS, admitting `private=0`/magnets under `require_private_torrents = true`, bypassing `use_default_strict_whitelist = true`, spoofing compile-time `Monarr/X.Y.Z` / `-MNxxxx-`, or fabricating tracker uploaded/downloaded stats). |
| **Boundary Bypass** | **26–35** | Bypassing `net_guard` SSRF rules (reaching LAN/RFC1918/link-local/CGNAT/metadata IPs or privileged ports via redirect/DNS/parser quirks); escaping `download_roots`; `SafeHardlink` bug deleting external `nlink > 1` hardlinked media or mutating hardlinks without `break_hardlink_cow`; bypassing `[mcp]` two-phase `confirm_token` or untrusted-data fencing; bypassing `/mcp` or `/api/v2/*` auth, login lockout, or CSRF origin checks. |
| **Reliability / Protocol Manners** | **15–25** | Daemon crash/panic or persistent DoS triggered by malformed peer/tracker/torrent/TOML input; resume-state (`0600`) corruption causing data loss/misreporting; SQLite `EXCLUSIVE` lock hang freezing MCP/HTTP/clean shutdown; tracker compliance flaw violating `min_interval`, dropping `event=stopped&numwant=0` on clean `SIGTERM`, or double-firing `event=completed`. |
| **Non-Trivial Functional** | **8–14** | Real bug breaking CLI subcommands (`init`, `verify-config`, `status`, `doctor`, `add`), MCP tool schemas/semantics, or `--qbit` `/api/v2/*` parity needed by Sonarr/Radarr/`cross-seed` without crossing security/tracker invariants; false-green `monarr-bt doctor` check. |
| **Trivial / Cosmetic** | **0–7** | Minor wording issue, formatting, lint, redundant code, or benign cosmetic UI/text nit without functional harm (**capped at \$0**). |

### B. Exploitability / Triggerability (`exploitability`, 0–25 points)

| Band | Score | Criteria |
|---|---|---|
| **Remote / Minimal Preconditions** | **22–25** | Triggered by unauthenticated peer/tracker network traffic, default HTTP/MCP surface, or standard private `.torrent` admission with zero race gymnastics. |
| **Normal Operational** | **15–21** | Triggered via crafted `.torrent` metadata, authenticated API/MCP/qBit requests, or ordinary `*arr`/CLI operations. |
| **Conditional / Race** | **8–14** | Requires tight concurrency timing, transient network outage, or specific multi-step state sequence. |
| **High Bar / Rare** | **1–7** | Requires privileged local config tampering, extreme resource exhaustion, or highly contrived preconditions. |

### C. Blast Radius & Default Exposure (`blast_radius`, 0–20 points)

| Band | Score | Criteria |
|---|---|---|
| **Default Config / All Users** | **16–20** | Affects default `monarr-bt serve` / Docker deployments out of the box with no opt-in flags. |
| **Common Optional Modes** | **9–15** | Requires widely used opt-in modes (`--qbit` / `[qbit]`, `bind_interface`, `proxy_url`) or affects multi-torrent shared state. |
| **Edge / Single Setup** | **1–8** | Narrow OS/architecture quirk or obscure optional setting. |

### D. Proof & Diagnostic Quality (`proof_quality`, 0–15 points)

| Band | Score | Criteria |
|---|---|---|
| **Automated Test + Root Cause** | **12–15** | Includes a crisp automated failing regression test (`cargo test`, script, or PCAP) pinpointing exact root-cause file/line behavior (bonus clarity when paired with a minimal clean fix PR). |
| **Crisp Manual Repro** | **6–11** | Complete step-by-step deterministic CLI/HTTP/Docker replay with exact observed vs expected output. |
| **Minimal Repro** | **1–5** | Valid reproducer requiring maintainer triage effort to isolate the root mechanism. |

---

## 3. Hard Impact Ceilings & Tier Mapping (Anti-Gaming Rule)

To prevent a trivial bug from collecting high `exploitability` + `blast_radius` + `proof_quality` points and sneaking into a higher payout tier, **every submission is strictly bounded by its `core_invariant_impact` ceiling**:

### Step 1: Compute Score-Based Tier

| Total Score | Score Tier (`score_tier`) |
|---|---|
| `0–34` | `Tier 0` (\$0 — Non-Bounty) |
| `35–54` | `Tier 1` (\$25 ETH) |
| `55–72` | `Tier 2` (\$75 ETH) |
| `73–87` | `Tier 3` (\$150 ETH) |
| `88–100` | `Tier 4` (\$250 ETH) |

### Step 2: Apply Hard Impact Ceiling (`impact_ceiling_tier`)

| `core_invariant_impact` | Maximum Allowed Tier (`impact_ceiling_tier`) |
|---|---|
| `0–7` | `Tier 0` (\$0 — Non-Bounty) |
| `8–14` | `Tier 1` (\$25 ETH) |
| `15–25` | `Tier 2` (\$75 ETH) |
| `26–35` | `Tier 3` (\$150 ETH) |
| `36–40` | `Tier 4` (\$250 ETH) |

### Step 3: Final Recommended Tier

```text
final_recommended_tier = min(score_tier, impact_ceiling_tier)
```

**Worked Anti-Gaming Example:** A typo or harmless CLI help glitch (`impact = 3`) with `exploitability = 25 + blast = 20 + proof = 15 = 63` still maps to `min(Tier 2, Tier 0) = Tier 0 ($0)`. Likewise, a polished non-security `--qbit` pagination edge bug (`impact = 14`, total `74`) maps to `min(Tier 3, Tier 1) = Tier 1 ($25)`.

---

## 4. Machine-Gradable AI Assessment Prompt & Schema

When grading a submission with an AI assistant before `@getmonarr`'s final decision, supply the source files, the report, and this strict prompt + output contract:

```text
Evaluate this bug report strictly against docs/BOUNTY_RUBRIC.md and BOUNTY.md for getmonarr/monarrbt.
Rules:
1. Verify every claim directly against actual source code and reproduction evidence. Never accept unverified severity inflation.
2. Evaluate G1_REPRODUCIBLE, G2_IN_SCOPE_NON_TRIVIAL, G3_ORIGINAL, G4_SAFE_DISCLOSURE first. If ANY gate fails, set total_score=0 and recommended_tier="NON_BOUNTY" ($0).
3. Score the 4 anchored dimensions, apply impact_ceiling_tier = ceiling(core_invariant_impact), and compute recommended_tier = min(score_tier, impact_ceiling_tier).
4. Emit ONLY the JSON scorecard matching the schema below, followed by a concise 3-bullet maintainer summary. No payout decision is binding until @getmonarr signs off.
```

### Canonical AI Scorecard Schema (JSON)

```json
{
  "schema_version": "1.0.0",
  "submission_ref": "advisory-or-issue-id",
  "target_version": "0.1.0",
  "gates": {
    "G1_REPRODUCIBLE": { "status": "PASS", "evidence": "crates/monarr-bt/tests/... reproduces failure" },
    "G2_IN_SCOPE_NON_TRIVIAL": { "status": "PASS", "evidence": "Real SSRF IPv6-mapped IPv4 bypass" },
    "G3_ORIGINAL": { "status": "PASS", "evidence": "No prior advisory or issue matching root cause" },
    "G4_SAFE_DISCLOSURE": { "status": "PASS", "evidence": "Submitted privately via GitHub Security Advisory; redacted" }
  },
  "scores": {
    "core_invariant_impact": 33,
    "exploitability": 20,
    "blast_radius": 18,
    "proof_quality": 14
  },
  "total_score": 85,
  "score_tier": "TIER_3_HIGH",
  "impact_ceiling_tier": "TIER_3_HIGH",
  "recommended_tier": "TIER_3_HIGH",
  "recommended_usd": 150,
  "payout_asset": "ETH",
  "evidence_citations": [
    "crates/monarr-bt/src/net_guard.rs:123"
  ],
  "false_positive_or_inflation_flags": [],
  "maintainer_final_decision": {
    "status": "PENDING_GETMONARR_APPROVAL",
    "approved_tier": null,
    "approved_usd": null,
    "override_reason": null
  }
}
```
