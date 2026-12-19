# CODEPASS — Peer-to-Peer Voucher & Coupon Exchange

![HTML5](https://img.shields.io/badge/HTML5-Single--File-0B0B0B?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-0B0B0B?style=flat-square)
![Firebase](https://img.shields.io/badge/Firebase-Firestore_%26_Auth-0B0B0B?style=flat-square)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-Multimodal_OCR-0B0B0B?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-0B0B0B?style=flat-square)

**CodePass** is a real-time, peer-to-peer coupon and offer-code sharing platform built to stop unused vouchers, UPI scratch cards, and one-time discount codes from expiring in people's inboxes—connecting them with someone who can actually use them before they expire.

> **Live Demo:** [https://prithvity22.github.io/Codepass/](https://prithvity22.github.io/Codepass/)

---

## Why CodePass?

Most coupon websites are cluttered with expired, generic, or already-used promo codes. **CodePass** solves the three core challenges of peer-to-peer offer sharing:

1. **No Code Collisions:** Single-use vouchers stay masked until claimed (`-1 Karma`), so two people never try redeeming the same unique code.
2. **Built-In Supply Incentive:** A lightweight **Karma economy** encourages users to contribute spare codes (`+2 Karma` on share, `+1 Karma` when others verify your code worked).
3. **Zero Dead Clutter:** Codes automatically disappear the moment their expiry timestamp passes, while community **Worked / Failed** votes power a live reliability score.

---

## Key Features

* **Real-Time Global Vault:** Powered by Firebase Firestore (`onSnapshot`) so newly shared, claimed, verified, or deleted vouchers sync instantaneously across all users.
* **Single-Use Claim & Release Flow:** Claim a masked single-use voucher (`-1 Karma`) to reveal and copy it, vote **Worked/Failed**, or **Release** it back to the vault if you decide not to use it.
* **AI Smart Extract (Optional):** Paste raw promotional SMS/email text or upload a scratch-card screenshot to auto-fill brand, code, category, region, and expiry using the Gemini API (structured JSON schema output + exponential backoff retry).
* **Smart Filtering & Bookmarking:** Filter by category, region, code type, search keywords, or saved/bookmarked vouchers, and sort by **Expiring Soon**, **Newest**, or **Highest Trust**.
* **Personal Ledger & Patrons Leaderboard:** Track all vouchers you've claimed or shared, customize your display name, delete your own submissions, and climb the live community Karma leaderboard.
* **Minimalist Editorial UI:** Responsive **Bone Light** and **Obsidian Dark** themes with zero build steps.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Single-file HTML5, Vanilla ES Modules JavaScript, Tailwind CSS |
| **Database** | Firebase Cloud Firestore (real-time listeners) |
| **Authentication** | Firebase Anonymous Auth (zero-friction onboarding) |
| **AI / OCR** | Google Gemini API (Multimodal Vision + JSON Schema Extraction) |
| **Hosting** | GitHub Pages (zero-cost static hosting) |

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

## Self-Hosting & Local Setup

Because CodePass is engineered as a zero-build single-file web app, you can run or fork it in under 2 minutes:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/prithvity22/Codepass.git
   cd Codepass
   ```

2. **Connect your own Firebase project (optional for forks):**
   * Create a free project in the [Firebase Console](https://console.firebase.google.com/).
   * Register a Web App (`</>`), copy your `firebaseConfig`, and paste it inside `USER_CONFIG.firebase` in `index.html`.
   * Enable **Anonymous** sign-in under **Authentication → Sign-in method**.
   * Create a **Firestore Database** and publish the following security rules:
     ```javascript
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /artifacts/{appId}/public/data/coupons/{couponId} {
           allow read, create, update: if request.auth != null;
           allow delete: if request.auth != null && resource.data.sharedBy == request.auth.uid;
         }
         match /artifacts/{appId}/public/data/users/{userId} {
           allow read: if request.auth != null;
           allow create, update: if request.auth != null;
         }
       }
     }
     ```
   *(If no Firebase config is provided, CodePass automatically falls back to browser **Local Mode** using `localStorage`.)*

3. **Deploy on GitHub Pages:**
   * Push `index.html` and `README.md` to your `main` branch.
   * Go to **Repository Settings → Pages → Branch: `main` (`/root`) → Save**.

---

## Future Roadmap

* Wilson Score / Bayesian trust ranking for higher statistical reliability
* Semantic duplicate detection to prevent reposted promo codes
* Category & region-based personalized voucher recommendations
* Push/email alerts for saved brand drops

---

## License

Distributed under the **MIT License**. Feel free to fork, customize, and contribute!
