<div align="center">

<a href="https://timsvensonliveru-debug.github.io/lsync/"><img alt="lsync logo" src="assets/logo-full.svg" width="180"></a>

# lsync

**Your own sync server for Lampa**

Favorites, watch progress, settings and plugins stay the same on your TV, phone and browser.<br>
Your data lives at home, not on someone else's server.

[![Latest release](https://img.shields.io/github/v/release/timsvensonliveru-debug/lsync?label=release&color=7c5cff)](https://github.com/timsvensonliveru-debug/lsync/releases/latest)
![Status](https://img.shields.io/badge/status-beta-orange)
![Languages](https://img.shields.io/badge/languages-English%20%C2%B7%20Russian-555555)

**[Website](https://timsvensonliveru-debug.github.io/lsync/)** · [Install](#install) · [How it works](#how-it-works) · [Security](#security) · [Releases](https://timsvensonliveru-debug.github.io/lsync/versions.html)

</div>

---

## Features

| | |
|---|---|
| ⭐ **Favorites** | Bookmarks, Likes, Watch later and your own categories — on every device |
| ⏱ **Watch progress** | Start a movie on the TV and finish it on your phone right where you stopped |
| ⚙️ **Settings** | Interface, parser, TorrServer — in groups. You decide what syncs |
| 🧩 **Plugins** | One list for the whole family; each profile has its own set turned on |
| 👨‍👩‍👧 **Profiles** | A profile for everyone. The kids' profile has a simpler menu and a PIN to leave it |
| 💾 **Backups** | Device settings and the whole database go to your Telegram |
| 📺 **Remote control** | Works with a TV remote, a mouse and touch |
| 🌍 **At home and away** | On your home network and over the internet: a permanent Tailscale address, no port forwarding |
| 📱 **Manage it in Telegram** | A mini app in your bot — the same admin on your phone, only for the owner and the family group admins |
| 🏠 **Hosting for friends** | Add friends' families to your PC, up to 10: each has its own bot, group and data |

The interface is in English and Russian and follows your Lampa language.

## Install

You install the server once — on a computer, NAS or mini server that is usually on.
The links always point to the latest version.

| Download | How to install |
|---|---|
| <a href="https://github.com/timsvensonliveru-debug/lsync/releases/latest/download/lampa-sync-windows.exe"><img alt="Download for Windows" src="assets/download-windows.svg" width="440"></a> | Run it and follow the wizard. If a server is already installed, the wizard finds and updates it |
| <a href="https://github.com/timsvensonliveru-debug/lsync/releases/latest/download/lampa-sync-macos.zip"><img alt="Download for macOS" src="assets/download-macos.svg" width="440"></a> | Unzip to `~/lampa-sync`, then in a terminal: `sh install.sh` |
| <a href="https://github.com/timsvensonliveru-debug/lsync/releases/latest/download/lampa-sync-linux.zip"><img alt="Download for Linux" src="assets/download-linux.svg" width="440"></a> | Unzip to `~/lampa-sync`, then in a terminal: `sh install.sh` |
| <a href="https://github.com/timsvensonliveru-debug/lsync/releases/latest/download/lampa-sync-qnap-umbrel-docker.zip"><img alt="Download for QNAP · Umbrel · Docker" src="assets/download-qnap-umbrel-docker.svg" width="440"></a> | Instructions inside; image `ghcr.io/timsvensonliveru-debug/lampa-sync` |

Then in Lampa: **Settings → Extensions → Add plugin** → the address your server shows. A new device is approved
in the server's web admin, with a button in Telegram, or via an invite link — which lets it in right away.

The server updates itself (at night) — and only installs versions signed by the author.

## How it works

```text
  TV / phone / browser                      Your home server
  ┌──────────────────────┐                 ┌───────────────────────────────┐
  │ Lampa + mini-plugin  │ ◄── https ────► │ lsync: favorites, progress,   │
  │                      │                 │ settings, plugins             │
  └──────────────────────┘                 │ web admin · Telegram bot      │
                                           └───────────────────────────────┘
```

- **Mini-plugin** — a small Lampa plugin. On its own it only backs up your settings and restores them via your
  Telegram. With a server, it signs in to it and gets the main part, signed by the author.
- **Server** — yours: on a PC, a NAS, or a mini server. Without it Lampa works as usual; changes are delivered
  once the server is reachable again.
- **Telegram** — optional: the bot approves new devices and sends a daily database backup to your group,
  and you can manage the server from a mini app.

## Security

- Your data lives only on your server. No third-party servers.
- The code Lampa receives and every server update are **signed with the author's key**. The signature is checked
  on every start and before every update — they can't be swapped out, even through a compromised server or release.
- Signing in to Telegram (backups, bot setup) happens only for the duration of the operation, then it signs out.
- The web admin opens only on the server itself (or from your home network on a NAS) and only with its key.
- The Telegram mini app works only for the owner and the family group admins.

## Status & feedback

The project is in **beta testing**. Found a bug or have an idea? [Open an issue](../../issues/new) — include your
platform, the version (shown in the web admin), and what happened.

<sub>lsync is an independent project, not affiliated with the authors of Lampa or CUB.</sub>
