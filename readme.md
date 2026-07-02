# Strix 🦉

> **Your personal digital keeper.** Offline. Encrypted. Yours.

A single-file, zero-dependency password manager PWA with a Tarsi-inspired warm design and a cheeky owl mascot that covers his eyes (and peeks!) while you type.

![Version](https://img.shields.io/badge/version-3.0-7c3aed) ![License](https://img.shields.io/badge/license-MIT-059669) ![Storage](https://img.shields.io/badge/storage-local--only-f59e0b) ![Size](https://img.shields.io/badge/size-150KB-6b7280)

---

## ✨ Highlights

- 🔐 **Military-grade encryption** — AES-GCM 256 + PBKDF2-SHA256 (600,000 iterations) + HMAC-SHA256 integrity
- 🦉 **Playful owl mascot** — covers his eyes when you type your password, and sneaks a peek on every keystroke
- 📄 **Single HTML file** — no installer, no build step, no server. Just double-click and use
- 🌐 **100% offline** — your data never leaves your device (except optional HIBP check via k-anonymity)
- 🎨 **Modern SVG icons** — 33 clean outline icons, zero emoji dependencies
- 💜 **Tarsi-inspired design** — warm cream palette, deep purple accent, rounded soft cards
- 🌙 **Full dark mode** with Light / Dark / Auto options

---

## 🚀 Quick start

### Option 1: Double-click (easiest)
1. Download `Strix.html`
2. Double-click to open in your default browser
3. Create master password (min 12 characters, must score "Fair" or better)
4. Start adding entries!

### Option 2: Local server (recommended for daily use)
```bash
python -m http.server 8080
# Then open http://localhost:8080/Strix.html
```

## 🔐 Security

| Layer | Algorithm | Details |
|---|---|---|
| Key derivation | PBKDF2-SHA256 | 600,000 iterations |
| Vault encryption | AES-GCM 256 | Authenticated per-blob |
| Integrity check | HMAC-SHA256 | Detects tampering |
| Salt | 128-bit random | Unique per vault |
| IV | 96-bit random | Unique per blob |

## 📋 Full feature list

### 🔑 Password entries
- Multiple URLs, Custom fields, TOTP, Password history (10)
- HIBP breach check (k-anonymity)
- 20 site templates (Google, Gmail, Apple, GitHub, etc.)

### 🌱 Seed phrases
- BIP-39 autocomplete (2048 words) + validation
- 12/15/18/21/24 words, passphrase, derivation path
- 10 wallet templates (MetaMask, Ledger, etc.)

### 📝 Secure notes
Encrypted content with categories and tags

### 📊 Insights
Weak / Reused / Old / Strong / Breached password detection

### ⌨ Keyboard shortcuts
| Key | Action |
|---|---|
| `/` | Focus search |
| `N` | New password |
| `Shift+N` | New seed |
| `Ctrl+N` | New note |
| `Ctrl+L` | Lock vault |
| `G` | Generator |
