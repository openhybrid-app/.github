<p align="center">
  <img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/hero-banner.png" width="100%" alt="OpenHybrid — Strength. Endurance. Recovery.">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/badges/agpl.svg" alt="License: AGPL-3.0-only" height="26">
  &nbsp;
  <img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/badges/local-first-offline.svg" alt="Local-first and offline" height="26">
  &nbsp;
  <img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/badges/web-android.svg" alt="Web and Android 8+" height="26">
</p>

<h1 align="center">OpenHybrid</h1>

<p align="center">
  <strong>Strength. Endurance. Recovery.</strong><br>
  Open-source training for athletes who lift, run and train across disciplines.<br>
  Free, local-first and built around ownership of your training data.
</p>

<p align="center">
  <a href="https://openhybrid.app/demo"><strong>Try Demo →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://openhybrid.app/"><strong>Open Web App →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.37.1"><strong>Download Android Beta →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/openhybrid-app/OpenHybrid"><strong>Explore the repository</strong></a>
  &nbsp;·&nbsp;
  <a href="#documentation-and-community"><strong>Docs &amp; community</strong></a>
</p>

> **Available now:** the installable offline web app at [openhybrid.app](https://openhybrid.app/), the **interactive public demo at [openhybrid.app/demo](https://openhybrid.app/demo)**, and the signed Android 8.0+ **0.37.1 Personalisation &amp; Workout Views (0.37.0 hotfix)** public beta APK on [GitHub Releases](https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.37.1). The 0.37.0 feature release and earlier betas remain preserved. There is no Play Store listing; post-release physical-device and live integration acceptance remains open. The web demo is browser-only with synthetic data: native background GPS, closed-app rest alerts and Health Connect remain Android-app features. See the [release notes](https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.37.1) for installation, upgrade, backup advice and known beta limitations.

---

## One training picture

OpenHybrid brings serious strength logging, running and endurance work, and the recovery context between them into one focused app. It is deliberately local-first: your training lives on your device, with no account, no OpenHybrid backend and no cloud lock-in.

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/demo"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/demo-home-light.png" width="100%" alt="OpenHybrid interactive demo Home in Light theme showing today's planned Easy Run and Core workout, recovery readiness and the week ahead"></a>
      <br><sub><strong>Explore the interactive web demo.</strong> A fictional athlete with a realistic 16-week training history — no account and nothing touches your real data. <a href="https://openhybrid.app/demo">Open /demo →</a></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/demo"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/demo-cockpit-dark.png" width="100%" alt="Interactive demo active strength workout in Standard view, Studio dark, showing Upper Strength B, previous performance, set rows and rest dock"></a>
      <br><sub><strong>Log a workout in the browser.</strong> Start the sample session, enter sets and finish it in the isolated demo. Native background GPS and connected services remain Android-only or simulated.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/demo"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/demo-progress-light.png" width="100%" alt="Interactive demo Progress in Light theme showing 30-day volume momentum, a previous-period comparison and a personal record"></a>
      <br><sub><strong>See the strongest analytics.</strong> Momentum, records, plans, history, routines and sample routes are derived from synthetic records by the real calculation engines.</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/demo"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/demo-controls-dark.png" width="100%" alt="Demo mode controls sheet explaining the fictional synthetic athlete with Reset demo, Exit demo and Get started actions"></a>
      <br><sub><strong>Clear demo controls.</strong> Reset the sample athlete, exit to your own profile or get started with OpenHybrid. Demo data stays in its own isolated tab namespace.</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/demo"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/demo-focus-dark.png" width="100%" alt="Interactive demo active strength workout in Focus view, Studio dark, showing Back Squat, previous performance, next set and the rest dock"></a>
      <br><sub><strong>Focus view.</strong> Current exercise, next set, previous performance and rest dock over the same live session.</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/demo"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/demo-compact-dark.png" width="100%" alt="Interactive demo active strength workout in Compact view, Studio dark, showing denser Back Squat rows, all three sets and the rest dock"></a>
      <br><sub><strong>Compact view.</strong> Denser rows and folded secondary detail, preserving entries, completion and calculations.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/demo"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/demo-presets-light.png" width="100%" alt="Demo Settings Training Modules in Light theme showing Strength, Hybrid, Running and Custom experiences with Restore previous layout and independent Health copy"></a>
      <br><sub><strong>Strength, Hybrid, Running and Custom.</strong> Training presets stay independent of connected health; your Custom layout is saved and restorable.</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/demo"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/demo-weights-light.png" width="100%" alt="Demo Set options in Light theme showing Back Squat suggested weights 92.5 kg, 95 kg, 97.5 kg and 100 kg from the active plate setup"></a>
      <br><sub><strong>Equipment-aware weights.</strong> Suggestions come from the active plate and equipment setup; direct numeric entry stays available.</sub>
    </td>
  </tr>
</table>

<sub>Real captures of the public <code>/demo</code> experience (23 December 2026) with one coherent, entirely fictional synthetic athlete, generated training history, routes and progress images. The web demo is intentionally isolated and simulated; Android native capabilities are described below. No personal health or training data is used.</sub>

<sub>Real captures of the current app with one coherent, entirely fictional athlete, synthetic training data and a synthetic GPS route. No personal health or training data is used.</sub>

## Core capabilities

- **Experiences and workout views.** Choose Strength, Hybrid, Running or Custom training experiences — independent of connected health — and switch Standard, Focus or Compact workout views at any time. The live session keeps entries, completion, paused rest, scroll and calculations intact.
- **Strength training with explainable progression.** Fast set-by-set logging with previous values, suggested next loads, RIR/RPE, rest dock, warm-ups, supersets, per-side work, plate maths and equipment profiles. Direct numeric entry and completed-set corrections update totals and records immediately; equipment-aware weight suggestions cover bars/plates, dumbbells, stacks, bands and independent sides. Progression is deterministic and inspectable — Double, Linear, Rep-first or Autoregulated — with RIR- and equipment-aware holds.
- **Running and endurance.** Native Android GPS recording that keeps tracking with the screen off, live map and pace, pause/resume, splits, route history, best efforts and labelled race-time estimates. Manual runs and walks, plus local FIT activity import, sit beside your lifting.
- **Plans, routines and a real exercise library.** 58 built-in programmes, a multi-week plan studio with independent weekly layouts and executable workout copies, and 5,718 searchable exercises with 185 complete written guides and original anatomy-led discovery.
- **Hybrid load and recovery.** Resistance and cardio/conditioning load stay distinct, alongside external sport, sleep, resting heart rate, HRV and daily check-ins. Recovery shows readiness against your own baselines rather than a generic score.
- **Progress that stays honest.** Records, estimated 1RM, volume trends, muscle maps, bodyweight, measurements and custom date ranges use only what you actually logged. Estimates are labelled as estimates; missing data is never filled in.
- **Your data, portable.** Installable offline PWA, validated JSON/CSV/FIT portability, password-protected encrypted OHB backups, restore previews and optional encrypted backup to your own WebDAV/Nextcloud server from Android.

## Private by architecture

- **No account, ads or analytics.** No sign-up, no OpenHybrid cloud, no advertising SDK, no first-party analytics or crash reporter. The static web host and optional OpenStreetMap map tiles still receive ordinary HTTP request metadata.
- **On-device records.** App state lives in `localStorage`; GPS routes, sensor streams and progress photos live in IndexedDB. The Android shell adds an app-private atomic state mirror and disables Android cloud backup.
- **Optional, explicit permissions and independent health controls.** Location is used only while a GPS run is active. Health Connect is read-only and field-by-field; notifications and exact alarms are optional. Denying a permission never deletes training history. Connected Health/Garmin preferences stay independent of training presets, and disabling Health also pauses native background sync work until re-enabled.
- **Yours to move.** Export and import validated backups at any time. Backups exclude credentials and encryption keys. Progress photos use a separate ZIP; original FIT binaries are not retained.
- **Honest guidance.** OpenHybrid provides general fitness information and training context, not medical advice, diagnosis or a treatment plan.

## Open source, built in the open

OpenHybrid is free software licensed under **AGPL-3.0-only**. The installable web app and the Android shell share one codebase and data format; the architecture, privacy boundaries, design system, roadmap and verification gates are documented in the open. Contributions, reproducible bug reports and careful feature proposals are welcome under the same licence.

### Platform availability

- **Web app / PWA — available now.** Installable offline at [openhybrid.app](https://openhybrid.app/). The first visit needs a connection; after that it works offline and updates on the next online launch. The **interactive public demo** at [openhybrid.app/demo](https://openhybrid.app/demo) shows a fictional athlete in an isolated per-tab demo namespace; it is the same web app with native integrations, backups, GPS and connected services disabled or simulated. Manual runs, walks and local FIT import work on web; native background GPS recording is Android-only.
- **Android 8.0+ app — public beta pre-release.** Download [OpenHybrid-0.37.1.apk](https://github.com/openhybrid-app/OpenHybrid/releases/download/v0.37.1/OpenHybrid-0.37.1.apk) (`4,461,352` bytes; `versionCode 1655`; SHA-256 `7f32b3c3555a0fb7dc0fb1242dcdb7fe8a50ebed116ce884f4b31dad1b161861`) and [SHA256SUMS.txt](https://github.com/openhybrid-app/OpenHybrid/releases/download/v0.37.1/SHA256SUMS.txt) from [GitHub Releases](https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.37.1). The `0.37.0` release and earlier public betas remain preserved. This is a pre-release beta, not a Play Store listing; the AAB is retained privately and source remains in `android/`. Physical Pixel 8 Pro acceptance and live Garmin/Health Connect checks are deferred to post-release testing and are not represented as complete.
- **Android-native capabilities — in the Android app/beta APK only.** Background GPS recording, closed-app rest alerts, read-only Health Connect (steps, sleep, resting heart rate and HRV), native notifications, share sheet, document/folder backup access and scheduled encrypted WebDAV backup. These are not available in the public web demo.
- **Optional Garmin integration — experimental, Android beta APK.** The Garmin Connect Personal API bridge is compiled into the public beta APK as an opt-in integration: each user supplies their own Garmin Personal API key, stored in Android Keystore and never included in backups, exports or logs. It is not in the web app, there is no Garmin watch app, and OpenHybrid is not affiliated with, endorsed by or sponsored by Garmin. Garmin's Personal API is intended for personal, non-commercial use; review Garmin's terms before configuring it. No Garmin endorsement or completed legal review is implied.
- **Not available:** Play Store release, public AAB download, iOS app, watch app, runtime AI coaching, accounts, cloud sync, exercise videos or photo animations.

## Documentation and community

- **Application source, issues and full documentation:** [openhybrid-app/OpenHybrid](https://github.com/openhybrid-app/OpenHybrid)
- **Getting started and feature details:** [README](https://github.com/openhybrid-app/OpenHybrid#readme)
- **Android 0.37.1 Personalisation & Workout Views (0.37.0 hotfix) release notes, download and checksums:** [GitHub Releases — v0.37.1](https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.37.1) · [0.37.0 feature release](https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.37.0)
- **Interactive public demo:** [openhybrid.app/demo](https://openhybrid.app/demo) — isolated fictional athlete with sample training history and no account.
- **Product direction, architecture, design system and roadmap:** [PRODUCT.md](https://github.com/openhybrid-app/OpenHybrid/blob/main/PRODUCT.md) · [ARCHITECTURE.md](https://github.com/openhybrid-app/OpenHybrid/blob/main/ARCHITECTURE.md) · [DESIGN_SYSTEM.md](https://github.com/openhybrid-app/OpenHybrid/blob/main/DESIGN_SYSTEM.md) · [ROADMAP.md](https://github.com/openhybrid-app/OpenHybrid/blob/main/ROADMAP.md)
- **Contributing and conduct:** [Contributing guide](https://github.com/openhybrid-app/OpenHybrid/blob/main/CONTRIBUTING.md) · [Code of Conduct](https://github.com/openhybrid-app/OpenHybrid/blob/main/CODE_OF_CONDUCT.md)
- **Issues and feature requests:** [Open an issue](https://github.com/openhybrid-app/OpenHybrid/issues/new/choose) (GitHub Discussions are not currently enabled)
- **Security and privacy reports:** [Security policy](https://github.com/openhybrid-app/OpenHybrid/blob/main/SECURITY.md) · [Report a vulnerability privately](https://github.com/openhybrid-app/OpenHybrid/security/advisories/new)
- **Licence and attributions:** [AGPL-3.0-only](https://github.com/openhybrid-app/OpenHybrid/blob/main/LICENSE) · [NOTICE.md](https://github.com/openhybrid-app/OpenHybrid/blob/main/NOTICE.md)

## Support and contact

OpenHybrid is free, open source and independently developed. Support is completely optional and every feature remains available to everyone.

- **General and project enquiries:** [contact@openhybrid.app](mailto:contact@openhybrid.app)
- **User support:** [support@openhybrid.app](mailto:support@openhybrid.app)
- **Bug reports and feature requests:** [GitHub Issues](https://github.com/openhybrid-app/OpenHybrid/issues/new/choose)
- **Security vulnerabilities:** report privately to [security@openhybrid.app](mailto:security@openhybrid.app) or through [GitHub private vulnerability reporting](https://github.com/openhybrid-app/OpenHybrid/security/advisories/new). Never post exploit details, credentials or personal data publicly.
- **Support channels guide:** [SUPPORT.md](https://github.com/openhybrid-app/OpenHybrid/blob/main/SUPPORT.md)

<p>
  <a href="https://ko-fi.com/openhybrid"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/badges/ko-fi.svg" alt="Buy me a coffee for OpenHybrid on Ko-fi" width="236" height="44"></a>
</p>

Every contribution is appreciated. All features remain available to everyone; there are no supporter-only tiers, pop-ups, reminders or home-screen prompts, and the app embeds no payment widget, script or tracking pixel. Links open externally only when you choose them.

<p align="center">
  <a href="https://openhybrid.app/"><strong>Open Web App →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/openhybrid-app/OpenHybrid"><strong>Explore the repository</strong></a>
</p>

<p align="center">
  <sub>OpenHybrid is free software under AGPL-3.0-only · © 2026 the openHybrid contributors · <a href="https://openhybrid.app/">openhybrid.app</a></sub>
</p>
