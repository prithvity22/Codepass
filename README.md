# CODEPASS — Peer-to-Peer Voucher & Coupon Exchange

![HTML5](https://img.shields.io/badge/HTML5-Single--File-0B0B0B?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-0B0B0B?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-Firestore_%26_Auth-0B0B0B?style=flat-square)
![OCR](https://img.shields.io/badge/OCR-On--Device_Tesseract-0B0B0B?style=flat-square)
![License](https://img.shields.io/badge/License-All_Rights_Reserved-0B0B0B?style=flat-square)

**CodePass** is a real-time, peer-to-peer coupon and offer-code sharing platform built to stop unused vouchers, UPI scratch cards, and one-time discount codes from expiring in people's inboxes—connecting them with someone who can actually use them before they expire.

> **Live Platform:** [https://prithvity22.github.io/Codepass/](https://prithvity22.github.io/Codepass/)

---

## Why CodePass?

Most coupon websites are cluttered with expired, generic, or already-used promo codes. **CodePass** solves the three core challenges of peer-to-peer offer sharing:

1. **No Code Collisions:** Single-use vouchers stay masked until claimed (`-1 Karma`), so two people never try redeeming the same unique code.
2. **Built-In Supply Incentive:** A lightweight **Karma economy** encourages users to contribute spare codes (`+2 Karma` on share, `+1 Karma` when others verify your code worked).
3. **Zero Dead Clutter:** Codes automatically disappear once their expiry timestamp passes or if they reach **3 Failed** community votes, keeping the Vault clean and reliable.

---

## Key Features

* **Real-Time Global Vault:** Powered by Firebase Firestore (`onSnapshot`) so newly shared, claimed, verified, or deleted vouchers sync instantaneously across all users.
* **Single-Use Claim & Release Flow:** Claim a masked single-use voucher (`-1 Karma`) to reveal and copy it, vote **Worked/Failed**, or **Release** it back to the vault if you decide not to use it.
* **Smart Screenshot OCR Auto-Fill:** Upload a coupon/scratch-card screenshot or paste raw promo text to automatically extract the brand, code, discount title, expiry, and terms directly in the browser.
* **3-Strike Auto-Hide Protection:** Any voucher marked **Failed** by 3 members is automatically removed from the public Vault.
* **Smart Filtering & Bookmarking:** Filter by category, region, code type, search keywords, or saved/bookmarked vouchers, and sort by **Expiring Soon**, **Newest**, or **Highest Trust**.
* **Personal Ledger & Patrons Leaderboard:** Track all vouchers you've claimed or shared, customize your display name, manage your own submissions, and climb the live community Karma leaderboard.
* **Minimalist Editorial UI:** Responsive **Bone Light** and **Obsidian Dark** themes built for speed and clarity.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Single-file HTML5, Vanilla ES Modules JavaScript, Tailwind CSS |
| **Database** | Firebase Cloud Firestore (real-time listeners) |
| **Authentication** | Firebase Anonymous Auth (zero-friction onboarding) |
| **OCR / Extraction** | On-device Tesseract.js OCR with dark-mode preprocessing |
| **Hosting** | GitHub Pages |

---

## How the Karma Economy Works

| Action | Karma Change |
| :--- | :--- |
| New member starting balance | `3 Karma` |
| Share an active coupon code | `+2 Karma` |
| Another user marks your code as **Worked** | `+1 Karma` |
| Claim a **Single-Use** voucher | `-1 Karma` |
| Copy a **Reusable** promo code | `Free (0 Karma)` |

---

## Future Roadmap

* Wilson Score / Bayesian trust ranking for higher statistical reliability
* Semantic duplicate detection to prevent reposted promo codes
* Category & region-based personalized voucher recommendations
* Push/email alerts for saved brand drops

---

## Copyright & Usage Rights

**Copyright © 2026 Prithviraj Barate. All Rights Reserved.**

This project and its source code are proprietary and exclusively maintained by the author. Copying, forking, redistributing, modifying, or hosting any part of this platform without explicit written permission from the author is strictly prohibited.
