# Kimoop Lab — v0.3.6 Studio HD

### Inclusive Offline-First Educational App · Ages 5–99 · Application éducative inclusive hors-ligne · 5 à 99 ans

**Kimoop Lab** is a **100 % native Android** educational game (Kotlin + Jetpack Compose + Material 3) engineered for **calm, inclusive, lifelong learning** — from children (5–12) and teens (12–16) to young adults (16–21) and adults up to 99.

**Kimoop Lab** est un jeu éducatif Android **100 % natif** (Kotlin + Jetpack Compose + Material 3), conçu pour un **apprentissage calme, inclusif et tout au long de la vie** — des enfants (5–12 ans) et adolescents (12–16 ans) aux jeunes adultes (16–21 ans) et aux adultes jusqu'à 99 ans.

Published by **DATACOMSAT Lab** ([charter](https://datacomsat.com/charter/)). For now, Kimoop Lab is free, educational and non-commercial. / Publié par **DATACOMSAT Lab** ([charte](https://datacomsat.com/charter/)). À ce jour, Kimoop Lab est gratuit, éducatif et non commercial.

<p align="center">
  <img src="assets/home-fr.png" alt="Kimoop Lab v0.3.1 — Home / Accueil (FR)" width="240" />
  &nbsp;&nbsp;
  <img src="assets/target-2p-ar-rtl.png" alt="Kimoop Lab v0.3.1 — Target Mode 2P 180° Arabic RTL / Mode Visée 2J 180° arabe" width="240" />
  &nbsp;&nbsp;
  <img src="assets/badges.png" alt="Kimoop Lab v0.3.1 — Badges" width="240" />
</p>

> 📦 **Release APK / APK :** [**Release v0.3.6**](https://github.com/DATACOMSAT/kimoop-lab-showcase/releases/tag/v0.3.6) — signed release build · Android 7.0+ (API 24+) · **1.16 MiB (1 218 056 bytes)** · **0 permissions**
> 🔐 **SHA-256:** `bf825a26fd8410a74c2cc84c40035cb3d6971f738491dfd6512ecfa71a75cead` — Ed25519-signed checksum list (`SHA256SUMS.txt.sig`)
> 🎬 **4K UHD Showcase Video / Vidéo vitrine 4K UHD (16:9 landscape · paysage):** [`kimoop-lab-showcase-4k.mp4`](https://github.com/DATACOMSAT/kimoop-lab-showcase/releases/download/v0.3.4/kimoop-lab-showcase-4k.mp4) (3840×2160, 30 fps)
> 📱 **4K UHD Vertical Showcase Video / Vidéo vitrine 4K UHD verticale (9:16):** [`kimoop-lab-showcase-9x16-4k.mp4`](https://github.com/DATACOMSAT/kimoop-lab-showcase/releases/download/v0.3.4/kimoop-lab-showcase-9x16-4k.mp4) (2160×3840, 30 fps)

---

## ⚙️ Engineering & Product Highlights · Points forts techniques et produit

| Area · Domaine | What is built · Ce qui est réalisé |
|---|---|
| **Native architecture · Architecture native** | Kotlin + Jetpack Compose + Material 3, **zero WebView**, offline-first. Native code only — no embedded browser. / Code natif uniquement, sans navigateur embarqué. |
| **Privacy by design · Confidentialité native** | **0 Android permissions**, **0 ads**, **0 trackers**, fully playable offline. / **0 permission**, **0 publicité**, **0 traceur**, jouable entièrement hors-ligne. |
| **Lightweight & signed · Léger et signé** | Signed release APK of **1.16 MiB**, APK Signature Scheme **v2 + v3**, `minSdk 24` / `targetSdk 34`. |
| **Quality assurance · Assurance qualité** | **69 / 69 automated unit tests passing**. / **69 / 69 tests unitaires automatisés au vert**. |
| **Fair answers · Réponses équitables** | **Balanced anti-repetition `ChoiceShuffler`** across every mode (Quiz, Flash Challenge, Target Mode, Guess the Shadow, Choose Your Career, Board Journey — 1P & 2P): balanced position bags, designed to limit positional bias, **≤ 2 identical positions in a row**, FR/EN/AR kept perfectly aligned. / Mélange équilibré des 4 positions de réponse dans tous les modes, sans biais, ≤ 2 répétitions consécutives. |
| **Instant languages · Langues instantanées** | **Français · English · العربية** with full **right-to-left (RTL)** layout in Arabic, switched instantly. / Bascule instantanée FR / EN / AR avec mise en page RTL complète. |
| **2-Player engine · Moteur 2 joueurs** | **Simultaneous 2-Player** play on one device: **Face-to-face 180°** or **Side-by-side**, with per-player scores. / 2 joueurs simultanés sur un seul appareil : face-à-face 180° ou côte-à-côte. |
| **Family safety · Sécurité familiale** | **4 age bands** (5–12, 12–16, 16–21, adults). The 5–12, 12–16 and 16–21 bands are freely accessible; a parental PIN is required only for the adult band and for importing content packs. The PIN does not identify the player. / 4 tranches d'âge. Les tranches 5-12, 12-16 et 16-21 sont librement accessibles ; un code PIN parental n'est demandé que pour la tranche adulte et l'import de packs. Ce code n'identifie pas le joueur. |
| **Game modes · Modes de jeu** | *Board Journey / Parcours Plateau* (11 pillars), *Guess the Shadow / Devine l'ombre* (4 levels), *Free Quiz / Quiz libre*, *Target Mode / Mode Visée*, *Choose Your Career / Choisis ton métier* (22 careers), *Flash Challenge / Défi Éclair · 5 Q*; session lengths `10 / 20 / 30 / 50 Q`. |
| **Progression** | Levels & XP, streaks, **12 progression badges**, personal progress tracking. / Niveaux et XP, séries, **12 badges**, suivi du progrès. |
| **Content integrity · Intégrité du contenu** | Offline `.dcpack` content bundles with strengthened authenticity checks (v0.3.4), deterministic anti-fatigue and pillar-balancing logic, designed to scale to large multilingual question banks. / Authenticité des packs `.dcpack` hors-ligne renforcée (v0.3.4). |
| **Universal accessibility · Accessibilité universelle** | WCAG 2.2 AAA contrast, Okabe-Ito palettes + geometric symbols `▲ ● ■ ◆`, text up to 130 %, reduced motion, calm audio, break alerts — see below. |

---

## 📱 Live Android v0.3.1 Screenshot Gallery · Galerie de captures réelles Android v0.3.1

*Real device captures, cleaned of system bars (status bar and navigation bar removed). / Captures réelles sur appareil, épurées des barres système (barre d'état et barre de navigation retirées).*

### 🌍 Multilingual · Multilingue — Français · English · العربية (RTL)

<table>
  <tr>
    <th align="center">Français</th>
    <th align="center">English</th>
    <th align="center">العربية (RTL)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/home-fr.png" alt="Home screen in French" width="250" /></td>
    <td align="center"><img src="assets/home-en.png" alt="Home screen in English" width="250" /></td>
    <td align="center"><img src="assets/parcours-ar-rtl.png" alt="Board Journey in Arabic, right-to-left" width="250" /></td>
  </tr>
  <tr>
    <td align="center">Home · Accueil (FR)</td>
    <td align="center">Home · Accueil (EN)</td>
    <td align="center">Board Journey · Parcours (AR, RTL)</td>
  </tr>
</table>

### 👥 Simultaneous 2-Player 180° & Target Mode · 2 joueurs simultanés 180° et Mode Visée

<table>
  <tr>
    <th align="center">Guess the Shadow · Devine l'ombre</th>
    <th align="center">Flash Challenge · Défi Éclair</th>
    <th align="center">Target Mode · Mode Visée (AR, RTL)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/shadow-2p-180.png" alt="Guess the Shadow, 2 players face-to-face 180 degrees" width="250" /></td>
    <td align="center"><img src="assets/flash-2p-180.png" alt="Flash Challenge, 2 players face-to-face 180 degrees" width="250" /></td>
    <td align="center"><img src="assets/target-2p-ar-rtl.png" alt="Target Mode, 2 players 180 degrees, Arabic RTL, geometric symbols" width="250" /></td>
  </tr>
  <tr>
    <td align="center">2P Face-to-face 180° · 2J Face-à-face 180°</td>
    <td align="center">2P Face-to-face 180° · 2J Face-à-face 180°</td>
    <td align="center">2P 180° · Targets with ▲ ● ■ ◆ · Cibles avec ▲ ● ■ ◆</td>
  </tr>
</table>

### 🛡️ Family Safety, Parental Control & Progression · Sécurité familiale, contrôle parental et progression

<table>
  <tr>
    <th align="center">Age tiers · Tranches d'âge</th>
    <th align="center">Badges</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/tiers-parental.png" alt="Age tiers 5-12, 12-16, 16-21, Adults and 1 or 2 players settings" width="250" /></td>
    <td align="center"><img src="assets/badges.png" alt="My badges, 10 of 12 unlocked" width="250" /></td>
  </tr>
  <tr>
    <td align="center">5–12 · 12–16 · 16–21 · Adults &nbsp;|&nbsp; 1P / 2P<br/><small>Screenshot from an earlier build · Capture d’une version antérieure</small></td>
    <td align="center">10 / 12 unlocked · débloqués</td>
  </tr>
</table>

---

## ♿ Universal Accessibility & Adaptive Settings · Accessibilité universelle et réglages adaptatifs
### Low-Vision · Colorblind · Specific Pathologies — Malvoyants · Daltoniens · Pathologies spécifiques

Kimoop Lab is designed so that **the answer never depends on colour alone**, and so that every player can adapt the interface to their own visual, sensory or cognitive comfort.
Kimoop Lab est conçu pour que **la réponse ne dépende jamais de la seule couleur**, et pour que chaque joueur puisse adapter l'interface à son confort visuel, sensoriel ou cognitif.

| Feature · Fonction | How it helps · En quoi cela aide |
|---|---|
| 🎨 **Colorblind-safe palettes · Palettes adaptées au daltonisme** | **Okabe-Ito** palettes chosen to remain distinguishable for the main forms of colour-vision deficiency (deuteranopia, protanopia, tritanopia). / Palettes **Okabe-Ito** restant distinguables pour les principales formes de daltonisme. |
| ▲ ● ■ ◆ **Dual geometric encoding · Double codage géométrique** | Every answer and every target carries a **distinct geometric symbol** (`▲` triangle, `●` circle, `■` square, `◆` diamond) **in addition to** its colour — readable by colourblind and low-vision players alike. / Chaque réponse et chaque cible porte un **symbole géométrique distinct** en plus de sa couleur. |
| 🔆 **WCAG 2.2 AAA high contrast · Contraste élevé** | Text and interactive elements target the **WCAG 2.2 AAA** contrast level, supporting **low-vision** users. / Contraste visant le niveau **WCAG 2.2 AAA**, au service des personnes **malvoyantes**. |
| 🔠 **Scalable typography · Typographie agrandissable** | Text scaling **up to 130 %**, with layouts that stay usable (scroll fallback) at the largest size. / Agrandissement du texte **jusqu'à 130 %**, mise en page toujours utilisable. |
| 🌊 **Reduced-motion toggle · Réduction des animations** | Optional reduced motion for **vestibular**, **photosensitive** and **cognitive** comfort. / Option de réduction des animations pour le confort **vestibulaire**, **photosensible** et **cognitif**. |
| 🔈 **Calm, toggleable audio · Audio calme désactivable** | Soft sound design that can be switched off entirely for sensory-sensitive players or quiet environments. / Sons doux, entièrement désactivables. |
| ⏱️ **Screen-time break alerts · Alertes de pause** | **Configurable** break reminders to encourage healthy, balanced play sessions. / Rappels de pause **configurables** pour des sessions saines et équilibrées. |
| 🧭 **Adaptive roadmap · Feuille de route adaptative** | Planned expansion of **adaptive profiles** for additional **visual and cognitive pathologies**, co-designed around real user needs. / Extension prévue de **profils adaptatifs** pour d'autres **pathologies visuelles et cognitives**. |

---

## 🧭 Editorial Vision & Evolution · Vision éditoriale et évolution
### Ethics · Education · Entrepreneurship — Éthique · Éducation · Entrepreneuriat

Kimoop Lab evolves across **11 foundational pillars** — *History · Sciences · Thinking · Health · Personality · Education · Respect · Right & Wrong · Subsistence · Fairness · Nature & Ecology* / *Histoire · Sciences · Pensée · Santé · Personnalité · Éducation · Respect · Bien & Mal · Subsistance · Équité · Nature & Écologie* — and **4 isolated age tiers (`5–12`, `12–16`, `16–21`, `Adults–99`)**, toward **deep, realistic, real-world questions** with credible choices and strong pedagogical explanations.

Kimoop Lab évolue à travers **11 piliers fondamentaux** et **4 tranches d'âge** vers des **questions profondes, réalistes et ancrées dans la vie réelle**, avec des choix crédibles et des explications pédagogiques solides.

| Direction | Focus · Contenu | FR |
|---|---|---|
| ⚖️ **Ethics & civic integrity · Éthique et intégrité civique** | Critical thinking, respect, right vs. wrong, fairness, social responsibility, everyday ethical dilemmas. | Esprit critique, respect, bien et mal, équité, responsabilité sociale, dilemmes éthiques du quotidien. |
| 📚 **Practical education & life skills · Éducation pratique et savoirs de vie** | History, sciences, health, personality, subsistence, ecology, and essential everyday careers (*Choose Your Career · 22 careers*). | Histoire, sciences, santé, personnalité, subsistance, écologie et métiers essentiels du quotidien (*Choisis ton métier · 22 métiers*). |
| 🚀 **Entrepreneurial mindset · Esprit entrepreneurial** | Initiative, problem-solving, responsible management, the value of work, building sustainable projects. | Initiative, résolution de problèmes, gestion responsable, valeur du travail, construction de projets durables. |

Each question is adapted to its age tier, so younger players meet simple, concrete situations while older players and adults face richer reasoning — always with an explanation that teaches a useful reflex.
Chaque question est adaptée à sa tranche d'âge : situations simples et concrètes pour les plus jeunes, raisonnement plus riche pour les plus grands et les adultes — toujours avec une explication qui transmet un réflexe utile.

---

## 📦 Release · Version publiée

- **Release:** [`v0.3.6`](https://github.com/DATACOMSAT/kimoop-lab-showcase/releases/tag/v0.3.6) — `versionName 0.3.6`, `versionCode 10`
- **APK:** `kimoop-lab-v0.3.6-release-signed.apk` · signed release (APK Signature Scheme v2 + v3) · **1 218 056 bytes (1.16 MiB)** · 0 permissions · Android 7.0+ (API 24+)
- **SHA-256:** `bf825a26fd8410a74c2cc84c40035cb3d6971f738491dfd6512ecfa71a75cead`
- **Verify · Vérifier:** download `SHA256SUMS.txt`, `SHA256SUMS.txt.sig` and `datacomsat-release-ed25519.pub.pem` from the release, then:

  ```bash
  openssl pkeyutl -verify -pubin -inkey datacomsat-release-ed25519.pub.pem -rawin -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig
  # expected · attendu : Signature Verified Successfully
  sha256sum -c SHA256SUMS.txt
  ```

  Release public key fingerprint (SHA-256 of the PEM file) · Empreinte de la clé publique : `cdd7f2f77ef2892d5071a3023e9d2d46c2c05dc6c6258d9434c7c1ae483f8fce`.
- **Security · Sécurité:** v0.3.6 is an access and security update following an internal red team audit and a counter-audit of the fixes. The 5–12, 12–16 and 16–21 bands are freely accessible; a parental PIN is required only for the adult band and for content pack import. Earlier releases are obsolete. See [CHANGELOG.md](CHANGELOG.md), [SECURITY.md](SECURITY.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). / La v0.3.6 est une mise à jour d'accès et de sécurité, à la suite d'un audit interne par notre équipe Red Team et d'un contre-audit des correctifs. Les tranches 5-12, 12-16 et 16-21 sont librement accessibles ; un code PIN parental n'est demandé que pour la tranche adulte et l'import de packs. Les versions antérieures sont obsolètes.
- **4K Showcase Video · Vidéo vitrine 4K (16:9 landscape · paysage):** [`kimoop-lab-showcase-4k.mp4`](https://github.com/DATACOMSAT/kimoop-lab-showcase/releases/download/v0.3.4/kimoop-lab-showcase-4k.mp4) — 3840×2160 UHD, 30 fps
- **4K Vertical Showcase Video · Vidéo vitrine 4K verticale (9:16):** [`kimoop-lab-showcase-9x16-4k.mp4`](https://github.com/DATACOMSAT/kimoop-lab-showcase/releases/download/v0.3.4/kimoop-lab-showcase-9x16-4k.mp4) — 2160×3840 UHD, 30 fps

---

## 🔒 Intellectual Property · Propriété intellectuelle

<p align="left">
  <img src="assets/signature-mm.png" alt="M.M signature" width="70" /><br/>
  <strong>M.M</strong>
</p>

**© 2009–2026 M.M — All Rights Reserved / Tous droits réservés.**

This repository is strictly a public showcase and demo distribution by **DATACOMSAT**. The source code, complete multilingual question banks and content packs remain private and proprietary. See [LICENSE](LICENSE).

Ce dépôt est strictement une vitrine publique et une distribution de démonstration par **DATACOMSAT**. Le code source, les banques de questions multilingues complètes et les packs de contenu restent privés et propriétaires. Voir [LICENSE](LICENSE).
