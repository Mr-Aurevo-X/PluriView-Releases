[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)](LICENSE)

# PluriView

A local news reader for Windows: Belgium, France, Luxembourg, the European Union and the rest of the world, read straight from public feeds, grouped and cross-checked. Void Glow theme, French, English and Dutch interface.

**Windows 10 / 11 · 64-bit** · **unsigned** installer (SmartScreen may warn).

Download: [latest release](https://github.com/Mr-Aurevo-X/PluriView-Releases/releases/latest) → `PluriView_<version>_x64-setup.exe`. This repository only hosts the installers and the legal texts; the source code is private.

![PluriView](docs/screenshots/ui.png)

## What it does

- **Journal** — a front page that mixes everything, then five desks: Belgium, France, Luxembourg, Europe (EU institutions and legislation only) and World. Each source belongs to exactly one desk. Articles about the same story are grouped; a story published by at least two distinct outlets within 72 hours is marked *cross-checked*, otherwise it carries a *single source* badge. Headlines and excerpts are quoted as published (excerpt cut at 280 characters), never rewritten, with the outlet's name and a link to the original article.
- **Markets** — live quotes from free sources: stock indices BEL 20, AEX, CAC 40, DAX, Euro Stoxx 50 and S&P 500, gold and Brent (Yahoo Finance), the EUR/USD, EUR/GBP and EUR/CHF reference rates and the ECB key interest rates (European Central Bank). No crypto.
- **More** — Following, Glossary (politics, law, economics), Charter (method, sources and rights), Settings (source health, languages, theme, updates). In *Settings* you can switch off any built-in source and add up to 30 feeds of your own (https only).

Articles stay in their original language (French, Dutch, German, Luxembourgish, English). A story is translated only when you press *Translate*, and the result is labelled as machine translation.

Follows, read stories and settings stay on your computer. No account, no telemetry, no server of our own.

## Install

1. Download `PluriView_<version>_x64-setup.exe` from the [latest release](https://github.com/Mr-Aurevo-X/PluriView-Releases/releases/latest).
2. Run it and follow the installer, then start **PluriView** from the Start menu.
3. To update, run the newer installer over the existing install.

If SmartScreen shows "Windows protected your PC": *More info* → *Run anyway*. The binaries are not Authenticode-signed; this is a reputation warning, not an antivirus verdict.

### Requirements

- **WebView2 Runtime** — already present on an up-to-date Windows 10 / 11. Otherwise the installer fetches it, or:

```powershell
winget install -e --id Microsoft.EdgeWebView2Runtime
```

- An **Internet connection** (news feeds, quotes). Without one, the last copy of the journal stays readable.

## Updates

At launch, and then at the interval chosen in *Settings* (every 24 hours by default), PluriView reads `latest.json` from the latest release of this repository on `github.com` (read-only). If it is newer, a banner offers a link to the release page. Nothing is downloaded or installed automatically. The check can be turned off in *Settings*.

## Network

The public news feeds listed in the app (*Charter › Sources and rights*) and the feeds you add yourself, `query1.finance.yahoo.com` and `data-api.ecb.europa.eu` (quotes), `api.mymemory.translated.net` (only when you translate a story), `github.com` (release check). Details in [PRIVACY.md](PRIVACY.md).

## Not advice

PluriView is a reading tool. It writes no articles and gives no opinion. Quotes in the Markets tab are not investment advice.

Read-only distribution: no pull requests, no issues, no external contributions.

## License

PluriView is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE): free for personal, non-commercial use. Copyright (c) 2026 Mr-Aurevo-X. All rights reserved.

- [LICENSE](LICENSE) — the license text (French informative translation: [LICENSE.fr.md](LICENSE.fr.md))
- [NOTICE](NOTICE) — required notice and third-party credits
- [TRADEMARK.md](TRADEMARK.md) — names and logos
- [TERMS.md](TERMS.md) — terms of use · [PRIVACY.md](PRIVACY.md) — privacy

Headlines and excerpts belong to their publishers and authors. Market data: Yahoo Finance and the European Central Bank. Translation: MyMemory.
