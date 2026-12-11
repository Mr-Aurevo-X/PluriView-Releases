# Privacy Policy / GDPR — PluriView

Publisher: Mr-Aurevo-X · Product: PluriView  
Copyright (c) 2026 Mr-Aurevo-X. All rights reserved.

## 1. Publisher collection: none

Mr-Aurevo-X does **not** collect personal data. There is **no** analytics tracker, **no** crash-reporting telemetry, **no** user account, and **no** Mr-Aurevo-X server. PluriView has no backend of its own.

Because the publisher does not gather, store, or receive personal data, GDPR rights that assume a publisher-side filing (access / erasure on our servers) do not apply. You may uninstall the app and delete its local data at any time.

## 2. What stays on this computer

| Data | Where |
|------|-------|
| Settings (including switched-off sources and added feeds), followed stories, read stories, theme | WebView `localStorage` |
| Feed cache | `wire-cache.json` in the app's local data folder |
| Translation cache | `translations.json` in the app's local data folder |

The local data folder is `%APPDATA%\be.pluriview.desktop\` on Windows.

## 3. Network requests (not publisher telemetry)

| Request | Why | With whom |
|---------|-----|-----------|
| Public RSS / Atom feeds | Read the headlines | The outlets listed in the app, *Charter › Sources and rights* (43 feeds), minus those you switch off, plus the feeds you add yourself in **Settings** (https only, at most 30) |
| On-demand translation | Only when **you** press Translate on a story | `api.mymemory.translated.net` — **only that headline and excerpt leave this PC** |
| Market quotes | Markets tab, every two minutes while it is open | `query1.finance.yahoo.com` and `data-api.ecb.europa.eu` (fixed addresses built into the app) |
| Update check | At startup, then at the interval chosen in Settings (default every 24 h; can be turned off) | `github.com` and its release hosts, reading only `latest.json` from the public PluriView-Releases repository. Nothing is downloaded or installed |
| Article links | Opened when **you** click | The original outlet's site, under its own privacy policy |

These requests carry the usual technical data of any HTTP request (IP address, user agent). Each operator handles it under its own policy. No identifier, account, or reading history is added by PluriView.

## 4. Contact

GitHub: https://github.com/Mr-Aurevo-X
