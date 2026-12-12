# PluriView

[![PluriView version](https://img.shields.io/github/v/release/Mr-Aurevo-X/PluriView-Releases?style=flat-square&label=&color=e53935)](https://github.com/Mr-Aurevo-X/PluriView-Releases/releases/latest)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LICENSE)
[![Platform: Windows 10/11 x64](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-555?style=flat-square)](#download)

A local news reader for Windows: Belgium, France, Luxembourg, the European Union and the rest of the world, read straight from public feeds, grouped and cross-checked. French, English and Dutch interface.

This repository hosts the official installers. The source code is in [ViewKit](https://github.com/Mr-Aurevo-X/ViewKit) (`apps/pluriview`).

![PluriView](docs/screenshots/ui.png)

## Features

A local news reader for Belgium, France, Luxembourg, the European Union and the rest of the world.

- **Journal**: a front page that mixes everything, then five desks: Belgium, France, Luxembourg, Europe (EU institutions and legislation only) and World. A story published by two distinct domains within 72 hours is marked *cross-checked*; otherwise it carries a *single source* badge.
- **Markets**: quotes from free sources that need no key: stock indices (BEL 20, AEX, CAC 40, DAX, Euro Stoxx 50, S&P 500), gold and Brent (Yahoo Finance), EUR/USD, EUR/GBP and EUR/CHF reference rates and ECB key rates (European Central Bank). No crypto: that is CryptoView's job. The Yahoo Finance quotes come from an unofficial, undocumented endpoint that Yahoo does not offer to third parties; it may change or be blocked at any time.
- **More**: Following, Glossary (politics, law, economics), Charter (method, sources and rights), Settings.

Articles stay in their original language (French, Dutch, German, Luxembourgish, English); translation only happens on request and is labelled as machine translation. Interface in French, English and Dutch. The curated sources are listed in [`apps/pluriview/docs/sources.md`](https://github.com/Mr-Aurevo-X/ViewKit/blob/main/apps/pluriview/docs/sources.md).

Quotes in the Markets tab are not investment advice.

## Download

1. Download `PluriView_<version>_x64-setup.exe` from the [latest release](https://github.com/Mr-Aurevo-X/PluriView-Releases/releases/latest).
2. Check its SHA-256 against the one given in the release note:

   ```powershell
   Get-FileHash .\PluriView_2.1.0_x64-setup.exe -Algorithm SHA256
   ```

3. Run it, then start **PluriView** from the Start menu. To update, run the newer installer over the existing install.

Windows 10 or 11, x64, with the WebView2 Runtime (already present on an up-to-date Windows; otherwise `winget install -e --id Microsoft.EdgeWebView2Runtime`). The installer is not Authenticode-signed: if SmartScreen shows "Windows protected your PC", choose *More info* → *Run anyway*. That is a reputation warning, not an antivirus verdict.

**Updates.** At launch, then at the interval chosen in Settings (every 24 hours by default), PluriView reads `latest.json` from the latest release of this repository. If it is newer, a banner links to the release page. Nothing is downloaded or installed automatically; the check can be turned off in Settings.

## Privacy

No account, no telemetry, no Mr-Aurevo-X server. Every request goes straight from your computer to a public feed or data provider, which sees your IP address. [PRIVACY.md](PRIVACY.md) lists every host the app contacts, what stays on your computer and how to delete it all.

## Build from source

See the [ViewKit README](https://github.com/Mr-Aurevo-X/ViewKit#build-from-source): `npm install`, `npm run check`, then `npm run installer` in `apps/pluriview`.

## Security / Contributing

Issues are welcome (bugs, ideas). Pull requests are not accepted. Security issues: see [SECURITY.md](SECURITY.md) (private reporting). Please open issues in [ViewKit](https://github.com/Mr-Aurevo-X/ViewKit/issues) ([CONTRIBUTING.md](CONTRIBUTING.md)).

## License

Copyright (C) 2026 Mr-Aurevo-X. PluriView is free software under the [GNU General Public License v3.0 or later](LICENSE), provided as is, without warranty of any kind. See [NOTICE](NOTICE), [TERMS.md](TERMS.md), [TRADEMARK.md](TRADEMARK.md) (names and logos are not covered by the GPL) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). An unofficial French note is in [LICENSE.fr.md](LICENSE.fr.md).

Versions 2.0.6 and earlier were released under the PolyForm Noncommercial License 1.0.0 and remain under that license.

---

[mr-aurevo-x.github.io](https://mr-aurevo-x.github.io)
