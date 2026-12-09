# PluriView — Mr-Aurevo-X

A local news reader for Windows: Belgium, France, Luxembourg, the European Union and the rest of the world, read straight from public feeds, grouped and cross-checked. Void Glow theme, French, English and Dutch interface.

**Windows 10 / 11 · 64-bit** · PolyForm Noncommercial 1.0.0 · **unsigned** installer (SmartScreen may warn).

Release: [Latest](https://github.com/Mr-Aurevo-X/PluriView-Releases/releases/latest) → `PluriView_<version>_x64-setup.exe`  
Source: private repository (development only). This repository only hosts the installers and the legal texts.

---

## What it does

- **Journal** — a front page that mixes everything, then five desks: Belgium, France, Luxembourg, Europe (EU institutions and legislation only) and World. 43 public feeds from national, regional, European and international outlets and institutions. Articles about the same story are grouped; a story published by at least two distinct outlets within 72 hours is marked *cross-checked*, otherwise it carries a *single source* badge. Headlines and excerpts are quoted as published (excerpt cut at 280 characters), never rewritten, with a link to the original article.
- **Markets** — live quotes from free sources: Bitcoin, Ether, Solana and XRP in euros (CoinGecko), the EUR/USD reference rate and the ECB deposit and main refinancing rates (European Central Bank).
- **More** — Following, Glossary (politics, law, economics), Charter (method, sources and rights), Settings (source health, languages, theme, updates).

Articles stay in their original language (French, Dutch, German, Luxembourgish, English). A story is translated only when you press *Translate*, and the result is labelled as machine translation.

Follows, read stories and settings stay on your computer. No account, no telemetry, no server of our own.

## Install

1. Download `PluriView_<version>_x64-setup.exe` from [Releases](https://github.com/Mr-Aurevo-X/PluriView-Releases/releases/latest).
2. Run it and follow the installer, then start **PluriView** from the Start menu.
3. To update, run the newer installer over the existing install.

If SmartScreen shows “Windows protected your PC”: *More info* → *Run anyway*. The binaries are not Authenticode-signed; this is a reputation warning, not an antivirus verdict.

### Requirements

- **WebView2 Runtime** — already present on an up-to-date Windows 10 / 11. Otherwise the installer fetches it, or:

```powershell
winget install -e --id Microsoft.EdgeWebView2Runtime
```

- An **Internet connection** (news feeds, quotes). Without one, the last copy of the journal stays readable.

## Updates

At launch, and then at the interval chosen in *Settings* (every 24 hours by default), PluriView reads `latest.json` from the latest release of this repository on `github.com` (read-only). If it is newer, a banner offers a link to the release page. Nothing is downloaded or installed automatically. The check can be turned off in *Settings*.

## Network

The public news feeds listed in the app (*Charter › Sources and rights*), `api.coingecko.com` and `data-api.ecb.europa.eu` (quotes), `api.mymemory.translated.net` (only when you translate a story), `github.com` (release check). Details in [PRIVACY.md](PRIVACY.md).

## Not advice

PluriView is a reading tool. It writes no articles and gives no opinion. Quotes in the Markets tab are not investment advice.

## License

Copyright (c) 2026 Mr-Aurevo-X. All rights reserved.

[PolyForm Noncommercial 1.0.0](LICENSE) — free for personal, non-commercial use (French summary: [LICENSE.fr.md](LICENSE.fr.md)). Terms of use: [CGU.md](CGU.md) (French). Privacy: [PRIVACY.md](PRIVACY.md). Trademarks: [TRADEMARK.md](TRADEMARK.md). Required notice: [NOTICE](NOTICE).

Headlines and excerpts belong to their publishers and authors. Market data: CoinGecko and the European Central Bank. Translation: MyMemory.

Read-only distribution: no pull requests, no issues, no external contributions.
