<!-- Copyright © 2009–2026 M.M — All rights reserved. -->

# Changelog — Kimoop Lab

## [0.3.7] — 2026-12-30 — Educational edition

Current and only supported release (`versionCode 11`). Earlier public releases have been withdrawn.

> 30/12/2026: the adult band and PIN have been removed from the public app; Kimoop Lab is now a fully educational app with no permissions.

- **Adult band and access code removed**: the adult age band, its questions, the access-code feature and the content-pack import have been removed from the public app.
- **Educational content only**: three age bands — 5–12, 12–16 and 16–21 — with 231 questions (77 per band, across 11 pillars). All bands are freely accessible, and the app opens directly.
- **No permissions**: the app requests no Android permission and does not use the Internet. Nothing is collected, and the app works offline.
- **Clean upgrade**: when updating from an earlier version, data that the app no longer uses is removed from the device, and progress is kept.

Earlier security fixes remain documented in the security advisory [GHSA-rr4f-69wg-f7gj](https://github.com/DATACOMSAT/kimoop-lab-showcase/security/advisories/GHSA-rr4f-69wg-f7gj).

Third-party licence notices are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## [0.3.6] — 2026-12-30 — Access and security update

Withdrawn on 30/12/2026 and superseded by v0.3.7.

This release followed an **internal red team audit** and a counter-audit of the fixes.

- **Age bands**: the 5–12, 12–16 and 16–21 bands were freely accessible, and the app opened without requiring a code.
- **Access controls**: access controls for restricted content and content import were strengthened.
- **Content**: several questions were reworded as neutral, factual questions, and some health and money questions carried a note: general information, not medical or financial advice.

### Security fixes (reference framework: OWASP MASVS)

| ID | Severity | CVSS v3.1 | CWE | Affected versions | Fixed in | Description |
|---|---|---|---|---|---|---|
| KIMOOP-0.3.4-RT-01 (KL-05) | Medium | 4.6 | CWE-287, CWE-306 | <= 0.3.4 | 0.3.6 | Access control on restricted content strengthened. |
| KIMOOP-0.3.4-RT-02 (KL-07) | Low | 2.4 | CWE-312, CWE-916 | <= 0.3.4 | 0.3.6 | Protection of stored access-control data strengthened. |
| KIMOOP-0.3.4-RT-03 (KL-11) | Low | 0.0 | CWE-1127, CWE-1059 | <= 0.3.4 | 0.3.6 | Release packaging cleaned up. |
| KIMOOP-0.3.4-RT-04 | Low | 2.3 | CWE-307, CWE-367 | <= 0.3.5 | 0.3.6 | Access controls strengthened. |
| KIMOOP-0.3.4-RT-05 | Low | 2.0 | CWE-841, CWE-672 | <= 0.3.4 | 0.3.6 | Access control on content import strengthened. |
| KIMOOP-0.3.4-RT-06 | Info | 0.0 | CWE-20, CWE-561 | <= 0.3.4 | 0.3.6 | Age-band validation of content strengthened. |
| KIMOOP-0.3.5-RT-01 | Medium | 4.6 | CWE-667, CWE-400 | 0.3.5 | 0.3.6 | Reliability of access controls improved. |
| KIMOOP-0.3.5-RT-03 | Low | 1.8 | CWE-367, CWE-307 | 0.3.5 | 0.3.6 | Access controls strengthened. |

## [0.3.4] — 2026-12-30 — Access control & content authenticity hardening

Withdrawn on 30/12/2026. This release superseded the demo v0.3.1 and all earlier builds, which are obsolete and withdrawn.

Findings come from an **internal red team audit**, followed by a counter-audit of the fixes that approved v0.3.4 for publication. No critical or high-severity issue remains.

### Security fixes (affected: Kimoop Lab <= 0.3.3 · patched: 0.3.4)

| ID | Severity | CWE | Description |
|---|---|---|---|
| KL-01 | High | CWE-863 | Access control on age tiers strengthened. |
| KL-02 | High | CWE-345 | Authenticity of content packs strengthened. |
| KL-03 | Medium | CWE-862 | Access control on content import strengthened. |
| KL-04 | Medium | CWE-307 | Protection against repeated authentication attempts strengthened. |
| KL-06 | Low | CWE-20 | Age-tier validation of content strengthened. |
| KL-08 | Low | CWE-770 | Resource limits on content import strengthened. |
| KL-09 | Low | CWE-200 | Privacy of access-code entry strengthened. |
| KL-10 | Low | CWE-327 | Access-code protection aligned with standard cryptography. |

Release checksums are now signed with Ed25519 (`SHA256SUMS.txt.sig`, public key `datacomsat-release-ed25519.pub.pem`).

## [0.3.1-demo] — 2026-12-26 — obsolete, withdrawn

Studio HD demonstration build.

---

© 2009–2026 M.M — DATACOMSAT
