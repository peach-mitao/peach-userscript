<p align="center"><img src="https://peach.video/assets/peach-logo-192.webp" alt="Peach" width="88"></p>

# Peach Userscript

Send video codes from supported pages to your self-hosted Peach instance.

[Install script](https://update.sleazyfork.org/scripts/600821/Peach%20%E7%94%A8%E6%88%B7%E8%84%9A%E6%9C%AC.user.js) · [Peach](https://github.com/peach-mitao/peach) · [Site rules](docs/SITES.md) · [简体中文](README.zh-CN.md)

[![CI](https://img.shields.io/github/actions/workflow/status/peach-mitao/peach-userscript/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white)](https://github.com/peach-mitao/peach-userscript/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-AGPL--3.0--or--later-blue?logo=gnu&logoColor=white)](LICENSE)

## Features

- **Recognize and add**: detect a code on supported detail pages, or scan a page and add selected titles or all titles.
- **Track status**: check your library, see performers, and follow search, download, import and organization progress, including failures.
- **Recover from failures**: follow Peach's automatic retries for temporary errors, retry failed organization, or switch to another magnet when needed.
- **Continue in Peach**: Peach saves the task and handles cloud download and library import after the source page closes.
- **Match Peach**: sync the theme and accent, remember the launcher's position across windows, and choose where it appears; settings and updates stay in the script menu.

## Setup

1. Install [Tampermonkey](https://www.tampermonkey.net/) and the [userscript](https://update.sleazyfork.org/scripts/600821/Peach%20%E7%94%A8%E6%88%B7%E8%84%9A%E6%9C%AC.user.js). In Chrome, Edge and other Chromium browsers, turn on **Allow User Scripts** or developer mode in Tampermonkey's extension details; see the [Tampermonkey permission guide](https://www.tampermonkey.net/faq.php?locale=en&q=Q209).
2. Open your Peach instance, choose **Connect this browser** in its userscript settings, and confirm the address. Open a supported title page to check your library.
3. To download, configure a local download client or cloud drive and its target folder in Peach, then select the default channel. Library lookups work without a channel.
4. With an older Peach instance, enter its address and dedicated token in the script menu.

The browser must trust Peach's HTTPS certificate; HTTP supports loopback and private IPv4 addresses; tokens sent over LAN HTTP are unencrypted. Supported sites are maintained in [site rules](docs/SITES.md); registration does not establish live-site or end-to-end verification.

## Privacy

The dedicated token stays in userscript-manager storage. The script submits the code and a filtered source URL, not source-site cookies, player URLs or page contents. Peach manages cloud-drive credentials.

## Development

[Build and release](docs/DEVELOPMENT.md) · [API protocol](docs/PROTOCOL.md) · [Reuse](docs/REUSE.md) · [Report a problem](https://github.com/peach-mitao/peach-userscript/issues)

## License

[AGPL-3.0-or-later](LICENSE). See [NOTICE](NOTICE.md) for origins and dependencies.
