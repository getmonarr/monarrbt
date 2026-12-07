## Summary

<!-- Describe what this PR changes and why. Link related issues below. -->

Closes #

## Type of Change

- [ ] Bug fix (non-breaking change fixing an issue)
- [ ] Feature (non-breaking change adding functionality)
- [ ] Private-tracker compliance / security hardening
- [ ] Documentation / deployment / CI update
- [ ] Breaking change (requires migration notes and wire-identity review)

## Tracker-Compliance & Safety Invariants

- [ ] `bt-public-discovery` remains disabled by default (`PUBLIC_DISCOVERY_COMPILED == false`); no DHT, PEX, LSD, or `ut_metadata` leaks on private swarms
- [ ] Wire identity (`Monarr/M.m.p` / `-MN<M><m><pp>-`) remains compile-time derived and non-spoofable
- [ ] No passkeys, bearer tokens, `.torrent` payloads, or local filesystem paths appear in logs, errors, or committed files
- [ ] `#![forbid(unsafe_code)]` holds across all crates (`0` `unsafe` blocks)

## Verification

- [ ] `cargo fmt --all -- --check`
- [ ] `cargo clippy --locked --workspace --all-targets -- -D warnings`
- [ ] `cargo clippy --locked -p monarr-bt --all-features --all-targets -- -D warnings`
- [ ] `cargo test --locked --workspace`
- [ ] `cargo test --locked -p monarr-bt --all-features`
- [ ] `cargo deny --manifest-path bin/monarr-bt/Cargo.toml --locked check`
- [ ] `gitleaks detect --source . --no-git --no-banner --redact`
