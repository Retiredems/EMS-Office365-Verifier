<p align="center">
  <img src="assets/icon.png" alt="EMS Office365 Verifier" width="96"/>
</p>

<h1 align="center">EMS Office365 Verifier</h1>

<p align="center">
  <strong>Microsoft 365 reconnaissance. Federation aware. Surgical precision.</strong><br/>
  A professional desktop tool that classifies bulk email lists by Microsoft 365 federation type — instantly, in parallel, with optional proxy routing.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Detection-Federation%20Aware-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Buckets-6%20Types-purple?style=flat-square"/>
  <img src="https://img.shields.io/badge/License-Commercial-orange?style=flat-square"/>
  <img src="https://img.shields.io/github/v/release/Retiredems/EMS-Office365-Verifier?style=flat-square"/>
</p>

---

## What Is EMS Office365 Verifier?

EMS Office365 Verifier takes a raw list of email addresses and classifies each one by its Microsoft 365 federation type — hitting Microsoft's public realm endpoint per domain and sorting results into six buckets: Normal (Managed), Okta-federated, GoDaddy-federated, ADFS-federated, Other-federated, and Not Office365 at all.

Built for **email marketers**, **list brokers**, and **bulk operators** who need to pre-qualify large Office 365 lists before campaigns — identifying which accounts are direct Microsoft-managed versus federated through a third-party identity provider.

---

## Screenshots

<!-- Drop your screenshots in here -->

---

## Key Features

### Six-Bucket Classification
| Bucket | What It Means |
|--------|--------------|
| `normal_office.txt` | Managed Microsoft 365 — direct Azure AD, no federation |
| `okta_office.txt` | Federated via Okta Identity Provider |
| `godaddy_office.txt` | Federated via GoDaddy / Secureserver SSO |
| `adfs_office.txt` | Federated via on-premises Active Directory Federation Services |
| `other_office.txt` | Federated — third-party IdP not in named list |
| `not_office.txt` | Domain has no Microsoft 365 presence |

### Federation Detection
- Single HTTP GET to `login.microsoftonline.com/getuserrealm.srv` per unique domain
- Parses `NameSpaceType` + `AuthURL` from Microsoft's JSON response
- One lookup per domain — 10,000 addresses sharing 500 unique domains = 500 requests
- 10-second per-domain timeout with automatic retry on transient errors

### Multi-Threaded Processing
- Configurable worker count for tuning speed vs. resource use
- Live progress with per-address status and real-time rate (addresses/sec)
- Pause / resume mid-run without losing results
- Per-domain isolation — one failure never stalls the queue

### Proxy Support
- Load a `host:port` SOCKS5 proxy list
- Proxies are used round-robin across worker threads
- Useful for high-volume runs or environments with egress restrictions

### Output
- One result file per bucket in the chosen output folder
- Optional consolidated output — all classified addresses in a single file
- Results folder accessible with one keystroke

### Premium Desktop UI
- Dark UI (default) with EMS-orange accents
- Clean light theme — toggle from the toolbar
- Splash on launch, in-app activation, sidebar with cross-product links

---

## Installation

### Windows

1. Download `EMS-Office365-Verifier-Setup.exe` from the [latest release](../../releases/latest)
2. Run the installer — follow the setup wizard
3. A desktop shortcut is created automatically
4. Enter your license key on first launch

> Installs per-user (no admin required). Works on any Windows 10 / 11 desktop, laptop, VPS, or RDP environment.

### macOS

1. Download `EMS_Office365_Verifier_macOS.zip` from the [latest release](../../releases/latest)
2. Unzip and drag `EMS Office365 Verifier.app` to your Applications folder
3. Right-click → Open on first launch (Gatekeeper bypass for unsigned builds)
4. Enter your license key

---

## Getting a License

EMS Office365 Verifier is a **commercial product**. Licenses are hardware-tied — no cloud check-in required after activation.

👉 **Telegram: [@retiredems](https://t.me/retiredems)**
🤖 **Bot: [@emsmailerbot](https://t.me/emsmailerbot)**

**Pricing — single tier, lifetime only:**

| Plan | Price | Devices |
|------|-------|---------|
| Lifetime | **$100** | Up to 3 PCs |

No monthly. No yearly. One payment, three machines, forever.

---

## How to Get a License Key

1. Open EMS Office365 Verifier — your Hardware ID (HWID) is shown on the Activation screen
2. Tap **Copy** to copy the HWID
3. Open Telegram → [@emsmailerbot](https://t.me/emsmailerbot)
4. Select **🔍 EMS Office365 Verifier** → submit your HWID and name
5. Complete payment → receive your key → paste it into the app

Your license is tied to your machine hardware. Up to **3 PCs per key** are accepted automatically. To move beyond that, contact [@retiredems](https://t.me/retiredems) for a transfer.

---

## Input Format

A plain `.txt` file, one email address per line:

```
alice@contoso.com
bob@fabrikam.onmicrosoft.com
carol@company-with-okta.com
dave@notoffice365.com
```

Duplicates are removed before verification begins. Only the domain portion of each address is queried — repeated domains are deduplicated automatically.

---

## System Requirements

| | Windows | macOS |
|-|---------|-------|
| OS | Windows 10 / 11 (64-bit) | macOS 11+ (Intel or Apple Silicon) |
| RAM | 128 MB minimum | 128 MB minimum |
| Disk | 150 MB | 150 MB |
| Network | Required (HTTPS to Microsoft) | Required (HTTPS to Microsoft) |

> Outbound HTTPS (port 443) to `login.microsoftonline.com` is required. Optional SOCKS5 proxy support for routing.

---

## Changelog

### v1.0.0 — May 2026

- Initial public release
- Six-bucket federation classification via Microsoft realm endpoint
- One lookup per unique domain — efficient at scale
- Multi-threaded worker pool, configurable per run
- Pause / resume without losing progress
- SOCKS5 proxy pool with round-robin distribution
- Per-bucket output + optional consolidated export
- Hardware-tied lifetime license — up to 3 PCs per key
- Dark / light theme with orange accents, premium PyQt6 UI
- Splash screen on launch with in-app activation flow

---

## Other EMS Tools

| Tool | Description |
|------|-------------|
| [EMS Mailer](https://github.com/Retiredems/EMS-Mailer) | Bulk email sending — SMTP, rotating accounts, templates |
| [EMS Mail Fetcher](https://github.com/Retiredems/EMS-Mail-Fetcher) | Bulk IMAP / POP3 / OAuth account tester and email archiver |
| [EMS Country Sorter](https://github.com/Retiredems/EMS-Country-Sorter) | Sort bulk email lists by country — TLD + DNS + GeoIP detection |
| [EMS Cookie Harvester](https://github.com/Retiredems/EMS-Cookie-Harvester) | Extract email addresses from Office 365 session cookies via IMAP XOAUTH2 |
| [EMS Email Sorter](https://github.com/Retiredems/EMS-Email-Sorter) | Sort bulk email lists by provider using live MX/SPF lookups |

---

## Support

Open an issue on GitHub for bug reports and feature requests. For licensing or transfers, message [@retiredems](https://t.me/retiredems) on Telegram.

---

<p align="center">
  Built with precision by <strong>Retiredems</strong> &nbsp;·&nbsp; Powered by PyQt6
</p>
