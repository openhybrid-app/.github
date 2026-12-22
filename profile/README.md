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
  <a href="https://openhybrid.app/"><strong>Open the web app →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.35.0"><strong>Download Android beta →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/openhybrid-app/OpenHybrid"><strong>Explore the repository</strong></a>
  &nbsp;·&nbsp;
  <a href="#documentation-and-community"><strong>Docs &amp; community</strong></a>
</p>

> **Available now:** the installable offline web app at [openhybrid.app](https://openhybrid.app/) and the signed Android 8.0+ **0.35.0 Settings 4.0 Public Beta** APK on [GitHub Releases](https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.35.0). There is no Play Store listing; physical-device and live integration acceptance continues post-release. See the [release notes](https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.35.0) for installation, upgrade, backup advice and known beta limitations.

---

## One training picture

OpenHybrid brings serious strength logging, running and endurance work, and the recovery context between them into one focused app. It is deliberately local-first: your training lives on your device, with no account, no OpenHybrid backend and no cloud lock-in.

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/home-light.png" width="100%" alt="OpenHybrid Home in Light theme showing today's planned Strength B workout, recovery readiness and the week ahead"></a>
      <br><sub><strong>Today first.</strong> One next action, the week ahead and your recovery context.</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/workout-dark.png" width="100%" alt="Active strength workout in Studio dark showing a suggested next set of 150 kg by 6 and set-by-set logging"></a>
      <br><sub><strong>Log without friction.</strong> Suggested loads, previous results and fast set entry.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/run-live-dark.png" width="100%" alt="Native GPS run in progress on Android showing a live route map, distance, pace and finish controls"></a>
      <br><sub><strong>Run from the app.</strong> Native GPS recording, live map, pace and splits on Android.</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://openhybrid.app/"><img src="https://raw.githubusercontent.com/openhybrid-app/.github/main/assets/screenshots/recovery-dark.png" width="100%" alt="Recovery screen in Studio dark showing readiness of 83 out of 100 against a 14-day personal trend"></a>
      <br><sub><strong>Recover in context.</strong> Readiness measured against your own usual range.</sub>
    </td>
  </tr>
</table>

<sub>Real captures of the current app with one coherent, entirely fictional athlete, synthetic training data and a synthetic GPS route. No personal health or training data is used.</sub>

## Core capabilities

- **Strength training with explainable progression.** Fast set-by-set logging with previous values, suggested next loads, RIR/RPE, rest dock, warm-ups, supersets, per-side work, plate maths and equipment profiles. Progression is deterministic and inspectable — Double, Linear, Rep-first or Autoregulated — with RIR- and equipment-aware holds.
- **Running and endurance.** Native Android GPS recording that keeps tracking with the screen off, live map and pace, pause/resume, splits, route history, best efforts and labelled race-time estimates. Manual runs and walks, plus local FIT activity import, sit beside your lifting.
- **Plans, routines and a real exercise library.** 58 built-in programmes, a multi-week plan studio with independent weekly layouts and executable workout copies, and 5,718 searchable exercises with 185 complete written guides and original anatomy-led discovery.
- **Hybrid load and recovery.** Resistance and cardio/conditioning load stay distinct, alongside external sport, sleep, resting heart rate, HRV and daily check-ins. Recovery shows readiness against your own baselines rather than a generic score.
- **Progress that stays honest.** Records, estimated 1RM, volume trends, muscle maps, bodyweight, measurements and custom date ranges use only what you actually logged. Estimates are labelled as estimates; missing data is never filled in.
- **Your data, portable.** Installable offline PWA, validated JSON/CSV/FIT portability, password-protected encrypted OHB backups, restore previews and optional encrypted backup to your own WebDAV/Nextcloud server from Android.

## Private by architecture

- **No account, ads or analytics.** No sign-up, no OpenHybrid cloud, no advertising SDK, no first-party analytics or crash reporter. The static web host and optional OpenStreetMap map tiles still receive ordinary HTTP request metadata.
- **On-device records.** App state lives in `localStorage`; GPS routes, sensor streams and progress photos live in IndexedDB. The Android shell adds an app-private atomic state mirror and disables Android cloud backup.
- **Optional, explicit permissions.** Location is used only while a GPS run is active. Health Connect is read-only and field-by-field; notifications and exact alarms are optional. Denying a permission never deletes training history.
- **Yours to move.** Export and import validated backups at any time. Backups exclude credentials and encryption keys. Progress photos use a separate ZIP; original FIT binaries are not retained.
- **Honest guidance.** OpenHybrid provides general fitness information and training context, not medical advice, diagnosis or a treatment plan.

## Open source, built in the open

OpenHybrid is free software licensed under **AGPL-3.0-only**. The installable web app and the Android shell share one codebase and data format; the architecture, privacy boundaries, design system, roadmap and verification gates are documented in the open. Contributions, reproducible bug reports and careful feature proposals are welcome under the same licence.

### Platform availability

- **Web app / PWA — available now.** Installable offline at [openhybrid.app](https://openhybrid.app/). The first visit needs a connection; after that it works offline and updates on the next online launch. Manual runs, walks and local FIT import work on web; native background GPS recording is Android-only.
- **Android 8.0+ app — public beta pre-release.** Download the signed Garmin-enabled `0.35.0` Settings 4.0 APK (`versionCode 1651`) from [GitHub Releases](https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.35.0), with checksums and release notes. This is a pre-release beta, not a Play Store listing; source remains in `android/`. Physical Pixel 8 Pro acceptance and live Garmin/Health Connect checks are deferred to post-release testing and are not represented as complete.
- **Android-native capabilities — in the Android app/beta APK.** Background GPS recording, closed-app rest alerts, read-only Health Connect (steps, sleep, resting heart rate and HRV), native notifications, share sheet, document/folder backup access and scheduled encrypted WebDAV backup.
- **Optional Garmin integration — experimental, Android beta APK.** The Garmin Connect Personal API bridge is compiled into the public beta APK as an opt-in integration: each user supplies their own Garmin Personal API key, stored in Android Keystore and never included in backups, exports or logs. It is not in the web app, there is no Garmin watch app, and OpenHybrid is not affiliated with, endorsed by or sponsored by Garmin. Garmin's Personal API is intended for personal, non-commercial use; review Garmin's terms before configuring it. No Garmin endorsement or completed legal review is implied.
- **Not available:** Play Store release, public AAB download, iOS app, watch app, runtime AI coaching, accounts, cloud sync, exercise videos or photo animations.

## Documentation and community

- **Application source, issues and full documentation:** [openhybrid-app/OpenHybrid](https://github.com/openhybrid-app/OpenHybrid)
- **Getting started and feature details:** [README](https://github.com/openhybrid-app/OpenHybrid#readme)
- **Android 0.35.0 Settings 4.0 Public Beta release notes, download and checksums:** [GitHub Releases — v0.35.0](https://github.com/openhybrid-app/OpenHybrid/releases/tag/v0.35.0)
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
  <a href="https://openhybrid.app/"><strong>Open the web app →</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/openhybrid-app/OpenHybrid"><strong>Explore the repository</strong></a>
</p>

<p align="center">
  <sub>OpenHybrid is free software under AGPL-3.0-only · © 2026 the openHybrid contributors · <a href="https://openhybrid.app/">openhybrid.app</a></sub>
</p>
