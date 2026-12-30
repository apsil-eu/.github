## Summary

<!-- Briefly describe what this Pull Request changes and why. -->

- Related issue: <!-- #123 or N/A -->

## Verification

<!-- List the verification commands you ran locally. -->

## Mandatory Checklist

- [ ] **DCO 1.1 & inbound=outbound license**: Every commit includes a `Signed-off-by:` line (`git commit -s`) certifying the [Developer Certificate of Origin 1.1](https://developercertificate.org/) using a privacy-safe email (recommended: GitHub `noreply`), and my contribution is licensed under the repository's outbound license (**GNU AGPL-3.0** for `apsil-agent` / `apsil-web`; **MIT** for `apsil-contracts` and `packages/replay-core/default-pack.public.js`).
- [ ] **Original work & IP/privacy hygiene**: Zero `.p4k` files, zero CIG copyrighted assets, zero secrets (`*.local.json`, `.env`, keys, passphrases, tokens), zero `Client ID`s, and zero raw captures (`.apreplay`, `.jsonl`).
- [ ] **Relevant verification script passed**: Ran the repository verification gate (`verify_agent.ps1 -Profile public-local` / `verify_viewer.ps1` + `verify_web_suite.ps1` / `node scripts/validate-schemas.mjs`).
