<!-- Copyright © 2009–2026 M.M — All rights reserved. -->

# Changelog — Kimoop Lab

## [0.3.4] — 2026-12-30 — Parental control & content authenticity hardening

Current and only supported release (`versionCode 8`). Supersedes the demo v0.3.1 and all earlier builds, which are obsolete and withdrawn.

Findings come from an **internal red team audit**, followed by a counter-audit of the fixes that approved v0.3.4 for publication. No critical or high-severity issue remains.

### Security fixes (affected: Kimoop Lab <= 0.3.3 · patched: 0.3.4)

| ID | Severity | CWE | Description |
|---|---|---|---|
| KL-01 | High | CWE-863 | Parental access control on age tiers strengthened. |
| KL-02 | High | CWE-345 | Authenticity of content packs strengthened. |
| KL-03 | Medium | CWE-862 | Parental control on content import strengthened. |
| KL-04 | Medium | CWE-307 | Protection against repeated authentication attempts strengthened. |
| KL-06 | Low | CWE-20 | Age-tier validation of content strengthened. |
| KL-08 | Low | CWE-770 | Resource limits on content import strengthened. |
| KL-09 | Low | CWE-200 | Privacy of parental PIN entry strengthened. |
| KL-10 | Low | CWE-327 | PIN protection aligned with standard cryptography. |

Release checksums are now signed with Ed25519 (`SHA256SUMS.txt.sig`, public key `datacomsat-release-ed25519.pub.pem`).

A small number of low-severity hardening items are scheduled for the next release.

## [0.3.1-demo] — 2026-12-26 — obsolete, withdrawn

Studio HD demonstration build.

---

© 2009–2026 M.M — DATACOMSAT
