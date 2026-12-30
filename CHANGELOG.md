<!-- Copyright © 2009–2026 M.M — All rights reserved. -->

# Changelog — Kimoop Lab

## [0.3.6] — 2026-12-30 — Access and security update

Current and only supported release (`versionCode 10`). Supersedes v0.3.4 and earlier builds, which are obsolete.

This release follows an **internal red team audit** and a counter-audit of the fixes, which approved it for publication.

- **Age bands**: the 5–12, 12–16 and 16–21 bands are freely accessible, and the app opens without requiring a PIN.
- **Adult band**: the adult band stays closed until a parental PIN is created, and asks for that PIN whenever it is opened. Importing content packs remains protected by the PIN.
- **Content**: several adult-band questions were reworded as neutral, factual questions. Eleven health and money questions carry a note, in French, English and Arabic: general information, not medical or financial advice.

### Security fixes (reference framework: OWASP MASVS)

| ID | Severity | CVSS v3.1 | CWE | Affected versions | Fixed in | Description |
|---|---|---|---|---|---|---|
| KIMOOP-0.3.4-RT-01 (KL-05) | Medium | 4.6 | CWE-287, CWE-306 | <= 0.3.4 | 0.3.6 | Parental access control on the adult age band strengthened. |
| KIMOOP-0.3.4-RT-02 (KL-07) | Low | 2.4 | CWE-312, CWE-916 | <= 0.3.4 | 0.3.6 | Protection of stored parental PIN data strengthened. |
| KIMOOP-0.3.4-RT-03 (KL-11) | Low | 0.0 | CWE-1127, CWE-1059 | <= 0.3.4 | 0.3.6 | Release packaging cleaned up. |
| KIMOOP-0.3.4-RT-04 | Low | 2.3 | CWE-307, CWE-367 | <= 0.3.5 | 0.3.6 | Parental access controls strengthened. |
| KIMOOP-0.3.4-RT-05 | Low | 2.0 | CWE-841, CWE-672 | <= 0.3.4 | 0.3.6 | Parental control on content import strengthened. |
| KIMOOP-0.3.4-RT-06 | Info | 0.0 | CWE-20, CWE-561 | <= 0.3.4 | 0.3.6 | Age-band validation of content strengthened. |
| KIMOOP-0.3.5-RT-01 | Medium | 4.6 | CWE-667, CWE-400 | 0.3.5 | 0.3.6 | Reliability of parental access controls improved. |
| KIMOOP-0.3.5-RT-03 | Low | 1.8 | CWE-367, CWE-307 | 0.3.5 | 0.3.6 | Parental access controls strengthened. |

Third-party licence notices are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## [0.3.4] — 2026-12-30 — Parental control & content authenticity hardening

Superseded by v0.3.6. This release superseded the demo v0.3.1 and all earlier builds, which are obsolete and withdrawn.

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
