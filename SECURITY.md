<!-- Copyright © 2009–2026 M.M — All rights reserved. -->

# Security Policy — Kimoop Lab

Kimoop Lab is an offline-first Android educational app distributed as a signed APK. This repository is a public showcase: it contains no source code.

## Supported versions

| Version | Supported |
| ------- | --------- |
| 0.3.7   | :white_check_mark: |
| 0.3.6   | :x: (withdrawn) |
| <= 0.3.5 (including v0.3.4 and demo v0.3.1) | :x: (withdrawn) |

Security fixes are provided for the latest release only: **v0.3.7**.

> 30/12/2026: the adult band and PIN have been removed from the public app; Kimoop Lab is now a fully educational app with no permissions.

## Security advisories

- [Kimoop Lab security advisories](https://github.com/DATACOMSAT/kimoop-lab-showcase/security/advisories)
- [CHANGELOG.md](CHANGELOG.md) — per-finding summary.

## Reporting a vulnerability

**Please do not open a public issue for security problems.**

- **E-mail:** [security@datacomsat.com](mailto:security@datacomsat.com) (French or English).
- **GitHub Private Vulnerability Reporting:** on this repository, go to **Security** → **Advisories** → **Report a vulnerability**.

Policy: <https://datacomsat.com/security/> · Machine-readable contact: <https://datacomsat.com/.well-known/security.txt> (RFC 9116).

| Step | Target |
| ---- | ------ |
| Acknowledgement of the report | 7 days |
| Initial assessment and severity triage | 14 days |
| Fix or mitigation plan | 90 days |
| Coordinated public disclosure | after the fix |

## Verifying the APK

```bash
openssl pkeyutl -verify -pubin -inkey datacomsat-release-ed25519.pub.pem -rawin -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig
sha256sum -c SHA256SUMS.txt
```

Release public key fingerprint (SHA-256 of the PEM file): `cdd7f2f77ef2892d5071a3023e9d2d46c2c05dc6c6258d9434c7c1ae483f8fce`.

APK SHA-256 (v0.3.7): `634e0d25bf6605b349866e11d3a68b3463dcaaf6aa8b09e84ca2e0eb3bd949ad`.

## Notes

A small number of low-severity hardening items are scheduled for the next release.

---

© 2009–2026 M.M — DATACOMSAT
