# PocketSync

An offline-first personal expense, multi-account, recurring bills, and split-dues tracker for Android built with Jetpack Compose, Material 3, and local Room/SQLite storage.

---

## Features

* **Dashboard & Safe-to-Spend:** Track daily spending, monthly expenses against a customizable safe-to-spend limit, active dues, and 1-tap quick expense chips.
* **Multi-Account & Card Management:** Manage Cash in Hand, Bank Accounts, and Custom Cards/Wallets with transfers, deposits, low-balance alerts, expiry tracking, and balance masking (`••••`).
* **Expense Ledger, Money In & Budgets:** Log categorized UPI/Cash expenses with bill splitting, track incoming funds with 1st-week reminders, and set monthly category caps.
* **Split Dues Tracker:** Record lent and borrowed amounts per friend with partial or full settlements linked directly to your account balances.
* **Analytics & Exports:** Inspect 6-month spending trends, UPI vs. Cash ratios, category breakdowns, and export monthly **PDF** or **CSV** statements.
* **Recurring Bills & Recharge Plans:** Track monthly utility bills and prepaid mobile/metro pass validity with renewal reminders.
* **Home Screen Widget:** Pin a Glance widget showing liquid balance, today's spend, and 1-tap quick logging shortcuts.
* **Security & Encrypted Backups:**
  * Dual-mode **4-Digit App PIN** (salted SHA-256) and **Fingerprint / Face / Device Lock** with customizable auto-lock timeouts.
  * **Android Keystore AES-256-GCM** encrypted settings and password-protected JSON backup/restore.
  * Screenshot & Recent Apps privacy shield (`FLAG_SECURE`).
* **Material 3 Theming & OTA Updates:** Supports System, Light, Dark, and AMOLED Black themes, Android 12+ Material You dynamic colors, and in-app update checks via GitHub Releases.

---

## Tech Stack

* **Language & UI:** Kotlin, Jetpack Compose, Material 3, Material You Dynamic Color
* **Local Persistence:** Room (SQLite), Jetpack Preferences DataStore
* **Security:** Android Keystore (`AES/GCM/NoPadding`), AndroidX Biometric (`BiometricPrompt`), `FLAG_SECURE`
* **Background & Widgets:** WorkManager (daily reminders), Jetpack Glance (AppWidget)
* **Build & Optimization:** Gradle Kotlin DSL, KSP, R8 Minification & Resource Shrinking

---

## Installation

1. Open the [Releases](https://github.com/QlexBeta/PocketSync/releases/latest) page.
2. Download the latest **`app-release.apk`** onto your Android device (Android 8.0 / API 26 or higher).
3. Allow installation from your browser or file manager if prompted, then install and open **PocketSync**.
