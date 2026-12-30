<!-- Copyright © 2009–2026 M.M — All rights reserved. -->

# Changelog — Kimoop Lab

## [0.3.4] — 2026-12-30 — Parental control & content authenticity hardening

Current and only supported release (`versionCode 8`). Supersedes the demo v0.3.1 and all earlier builds, which are obsolete and withdrawn.

Findings come from an **internal red team audit**, followed by a counter-audit of v0.3.4 that approved it for publication. No critical or high-severity issue remains.

### Security
- **KL-01 (High) — fixed.** The active age tier is re-checked on cold start and before every game session; if it is locked, the app falls back to an unlocked tier (`5-12`). (OWASP MASVS-AUTH)
- **KL-02 (High) — fixed.** `.dcpack` content packs must carry a valid Ed25519 signature (`manifest.sig`) checked against the embedded public key. Unsigned, modified, or packs with unlisted entries are rejected. (CWE-345; MASVS-CODE)
- **KL-03 (Medium) — fixed.** Importing a local `.dcpack` from Settings now requires passing the adult gate / parental PIN first. (MASVS-AUTH)
- **KL-04 (Medium) — fixed.** Persistent failed-attempt counter with progressive lockout on the PIN and the adult gate: 30 s after 5 failures, then doubling up to 15 min. (CWE-307; MASVS-AUTH-1)
- **KL-05 (Medium) — partially fixed.** Once a parental PIN is configured, it is always required, with no fallback to the mental-arithmetic gate. (CWE-287; MASVS-AUTH-1, MASVS-AUTH-2)
- **KL-06 (Low) — fixed.** Unknown age tiers in a pack are rejected instead of being placed in `5-12`; cross-tier fallback pools removed. (CWE-20)
- **KL-07 (Low) — partially fixed.** PBKDF2-HMAC-SHA256 iterations raised from 12,000 to 100,000. Hardware-backed Android Keystore storage is deferred. (CWE-916, CWE-312; MASVS-STORAGE-1, MASVS-CRYPTO-1)
- **KL-08 (Low) — fixed.** Pack reads are bounded to 48 MiB before loading into memory.
- **KL-09 (Low) — fixed.** PIN creation and confirmation fields are masked; `FLAG_SECURE` enabled against screenshots and screen previews.
- **KL-10 (Low) — fixed.** The custom SHA-256 fallback was replaced by standard RFC 2898 PBKDF2-HMAC-SHA256. (MASVS-CRYPTO-1)
- **KL-11 (Low) — fixed.** Obsolete build artefacts removed; single APK `kimoop-lab-v0.3.4-release-signed.apk` with Ed25519-signed `SHA256SUMS.txt`.

### Known limitations (stated openly)
- **First launch without a PIN (Medium, CVSS 3.1: 4.6):** until a parent sets a PIN, the adult gate is a mental-arithmetic question, a comfort barrier rather than a security control. Parents are encouraged to set a 6-digit PIN.
- **Android Keystore (Low):** the PIN hash is protected by the Android app sandbox and `allowBackup="false"`, not yet by hardware-backed storage.
- **Lockout and the device clock (Low, CVSS 3.1: 2.3):** the progressive lockout relies on the device clock and can be shortened by changing the date and time.
- **Pending pack import (Low, CVSS 3.1: 2.0):** leaving the adult gate after requesting a pack import can later reopen the file picker unexpectedly.

## [0.3.1-demo] — 2026-12-26 — obsolete, withdrawn

Studio HD demonstration build.

---

© 2009–2026 M.M — DATACOMSAT
