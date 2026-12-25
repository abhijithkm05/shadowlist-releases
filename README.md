# ShadowList - Official Android Releases

Official signed Android APK releases and SHA-256 verification checksums for **[ShadowList](https://shadowlist.app)** — an offline-first, energy-based daily task manager, focus timer, micro-journal, and context-grounded Gemini AI coach for Web and Android.

> **Latest Release:** [Download Latest Android APK](https://github.com/abhijithkm05/shadowlist-releases/releases/latest) · **Web App (PWA):** [shadowlist.app](https://shadowlist.app)

---

## Why ShadowList

- **Energy-First Execution:** Match tasks to your real daily stamina with an interactive Energy Dial (*Energized, Steady, Tired, Scattered*) and 1-tap **Low-Battery Rescue**.
- **Built-In Focus & Micro-Journal:** Pair focused work sprints with 30-second daily reflections in one calm workspace.
- **Assistive Gemini AI Coach:** Three context-grounded roles (*Daily Coach*, *Journal Mirror*, *Quick Triage*) that suggest plans and wait for your approval.
- **Privacy & Ownership First:** Browser-local `.ics` calendar import (zero OAuth calendar uploads), cross-device cloud sync on every plan (including the $0 forever Starter tier), and full Markdown/JSON export.

---

## Android Installation (TWA)

ShadowList for Android is packaged as a lightweight (~1.3 MB) **Trusted Web Activity (TWA)** verified via Digital Asset Links (`https://shadowlist.app/.well-known/assetlinks.json`), giving you native fullscreen launch, offline caching, and automatic web updates without bloated APK downloads.

1. Download **`ShadowList-v*.apk`** and **`SHA256SUMS.txt`** from the [Latest Release](https://github.com/abhijithkm05/shadowlist-releases/releases/latest).
2. *(Recommended)* Verify the APK checksum before installing (see below).
3. Open the downloaded `.apk` on your Android device and allow installation from your browser or file manager if prompted.

---

## Verify APK Integrity (SHA-256)

Every release starting with `v2.6.0` includes a `SHA256SUMS.txt` file matching the signed APK.

**Latest verified build (`v2.6.0`):**
```text
66424435faf79fe48d5dc69724aedf172461637a04115736af4324d108e8e331  ShadowList-v2.6.0.apk
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\ShadowList-v2.6.0.apk -Algorithm SHA256
```

**macOS / Linux:**
```bash
sha256sum -c SHA256SUMS.txt
```

---

## Release History

| Version | Notes | Download |
| :--- | :--- | :--- |
| **v2.6.0** | Rebranded to **ShadowList** (`shadowlist.app`), signed Android TWA + `SHA256SUMS.txt` | [View Release](https://github.com/abhijithkm05/shadowlist-releases/releases/tag/v2.6.0) |
| **v2.5.0** | Legacy pre-rebrand Android build (`ShadowLog`) | [View Release](https://github.com/abhijithkm05/shadowlist-releases/releases/tag/v2.5.0) |
| **v2.4.2** | Legacy pre-rebrand Android build (`ShadowLog`) | [View Release](https://github.com/abhijithkm05/shadowlist-releases/releases/tag/v2.4.2) |

---

## Official Links & Support

- **Web App:** [https://shadowlist.app](https://shadowlist.app)
- **Features & Pricing:** [Features](https://shadowlist.app/features) · [Compare](https://shadowlist.app/compare) · [Pricing](https://shadowlist.app/pricing)
- **Trust & Legal:** [Privacy Policy](https://shadowlist.app/privacy) · [Terms](https://shadowlist.app/terms) · [Refund Policy](https://shadowlist.app/refund)
- **Profiles:** [Crunchbase](https://www.crunchbase.com/organization/shadowlist) · [Peerlist](https://peerlist.io/abhijithkm/project/shadowlist) · [Indie Hackers](https://www.indiehackers.com/product/shadowlist) · [F6S](https://www.f6s.com/shadowlist) · [Trustpilot](https://www.trustpilot.com/review/shadowlist.app) · [SaaSHub](https://www.saashub.com/shadowlist)
- **Support & Bug Reports:** [support@shadowlist.app](mailto:support@shadowlist.app) or open an issue in this repository.

---

*Built and maintained by [Abhijith K M](https://github.com/abhijithkm05).*
