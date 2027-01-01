# ShieldBlock — Manifest V3 Ad & Tracker Blocker

[![Release](https://img.shields.io/badge/release-v1.0.2-38BDF8?style=flat-square)](https://github.com/renartacayle/shieldblock/releases/tag/v1.0.2)
[![Download ZIP](https://img.shields.io/badge/download-shieldblock--v1.0.2.zip-10B981?style=for-the-badge)](https://github.com/renartacayle/shieldblock/releases/latest)
[![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](manifest.json)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

Lightweight, fast **Manifest V3** browser extension for network-level ad blocking, cosmetic element hiding, per-site whitelisting, and YouTube ad fast-forward/auto-skip.

---

## Key Features
1. **Network-Level Blocking (`declarativeNetRequest`)**: Blocks 118+ major ad & tracker domains directly inside the browser engine with low CPU/RAM overhead.
2. **Cosmetic Filtering**: Hides empty ad containers and dynamically injected banners using CSS rules and `MutationObserver`.
3. **YouTube Ad Shield & Auto-Skipper**: Accelerates (16×), mutes, auto-clicks *Skip Ad*, clears anti-adblock popups, and hides feed/sidebar promo slots.
4. **Popup Control Center**: Global toggle, per-domain whitelist, active/total blocked counters, and toolbar badge count.

---

## Install (2 Minutes)

### Option 1 — Download Pre-Built `.zip` (Recommended)
1. Download **`shieldblock-v1.0.2.zip`** from the **[Latest Release](https://github.com/renartacayle/shieldblock/releases/latest)**.
2. Extract the archive to a permanent folder.
3. Open `chrome://extensions` (or `edge://extensions`, `brave://extensions`).
4. Enable **Developer mode**, click **Load unpacked**, and select the extracted folder.

### Option 2 — Clone Source
```bash
git clone https://github.com/renartacayle/shieldblock.git
```
Load the cloned directory as an unpacked extension via Developer mode.

## License

MIT — see [LICENSE](LICENSE).
