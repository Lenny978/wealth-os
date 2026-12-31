# LΞØNΛRD Wealth OS

Offline-first Progressive Web App (PWA) for personal finance and mobile-money agent tracking in Zambia (`ZMW`).

**Current version:** `v2.7.0` (build `a83f0c91d547`)

## Live App
Published via GitHub Pages at: **https://lenny978.github.io/wealth-os/**

## Privacy & Backups
- Financial records are stored in this browser's `localStorage`; they are not uploaded to this repository.
- The built-in review and coach calculate on this device. When using a Claude-backed review or answer, the app sends a financial summary and your question only after you press the relevant button.
- Built-in **Backup & Restore** in Settings includes:
  - One-tap **Export JSON** & **Share file**
  - **Import (Merge)** or **Restore (Replace)** from any backup file
  - Replace validates the backup and saves a recovery copy before changing records
  - **Export CSV** for Excel / Google Sheets
  - **7-day automatic daily snapshots** for instant recovery
- Optional **4-digit PIN lock** stored as a SHA-256 hash on your device.

## Features
- Daily opening & closing reconciliation (cash + float combined)
- 10% Personal (`Ready to spend`) / 90% Business split with staged Passive & Portfolio income unlocking
- Chronological Platform Fund ledger with transparent `60% fund / 10% personal / 30% reserve` profit split
- Credits vs. cash loans tracking with partial payments & undo
- Savings goals, Wealth goal pace tracker, and Cash flow runway forecast
- Optional monthly personal-spending budget with a progress meter and warning (never blocks recording)
- Offline Smart Weekly Money Review & instant coach Q&A
- One-tap Charging & Songs quick-add buttons
- Installable to Android / iOS home screen with automatic update detection via `version.json`
- Offline cache installation must complete before replacing an existing app cache
