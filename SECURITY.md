<!-- Copyright © 2009–2026 M.M — All rights reserved. -->

# Security Policy — Kimoop Lab

Kimoop Lab is an offline-first Android educational app distributed as a signed APK. This repository is a public showcase: it contains no source code.

## Supported versions

| Version | Supported |
| ------- | --------- |
| 0.3.4   | :white_check_mark: |
| <= 0.3.3 (including demo v0.3.1) | :x: (obsolete, withdrawn) |

Security fixes are provided for the latest release only: **v0.3.4**.

## Security advisories

- [Kimoop Lab security advisories](https://github.com/DATACOMSAT/kimoop-lab-showcase/security/advisories)
- [CHANGELOG.md](CHANGELOG.md) — per-finding status and known limitations.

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

APK SHA-256 (v0.3.4): `2c1614f4290ab080414503416c2d634a7d08e9f11a8f98924d0b52c5f34a0194`.

## For parents

Set a 6-digit parental PIN in the adult gate settings. Until a PIN is set, the adult gate is a mental-arithmetic question, which is a comfort barrier, not a security control.

---

© 2009–2026 M.M — DATACOMSAT
