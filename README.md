<img src="docs/banner.svg" width="100%" alt="Garimpo: new artists from what you already play. Windows and Linux.">

# Garimpo

[![Tests](https://github.com/Lobbyboya/garimpo/actions/workflows/testes.yml/badge.svg)](https://github.com/Lobbyboya/garimpo/actions/workflows/testes.yml)
[![Latest release](https://img.shields.io/github/v/release/Lobbyboya/garimpo)](https://github.com/Lobbyboya/garimpo/releases/latest)

**Garimpo** (Portuguese for *digging for gold*) is a desktop app for Windows and Linux that finds
new artists based on what you already listen to. It reads your taste from Spotify, Last.fm or a
short list you type, scores similar artists, and refreshes the recommendations as your listening
changes. Each person uses their own accounts.

The app's interface is only available in Brazilian Portuguese. This README gives the labels as
they appear on screen, with a translation in parentheses.

![The "Para você" (For you) tab: recommended artists with affinity bars, fan counts and filters](docs/para-voce.png)

| **Curadoria** (Curation), grouped by your taste | Themes |
|---|---|
| ![The Curadoria tab](docs/curadoria.png) | ![The theme picker in the settings](docs/temas.png) |

The screenshots show the current development version, which includes features that are
[coming in the next release](#coming-in-the-next-release).

## Features

Available in the latest release, v1.3.0:

- **Para você** (For you): a ranked list with an affinity bar and the artists of yours that led to
  each suggestion.
- **Curadoria** (Curation): the same recommendations grouped by your own taste, built from the
  genres of the artists you listen to most. There is no fixed genre list.
- **Prévias** (Previews): 30 seconds of each of the artist's 3 top tracks, from Deezer.
- **Salvos** (Saved): click the bookmark on a card to keep an artist. Recommendations change with
  what you listen to; saved artists don't. Each one shows when you saved it, which artist of yours
  it came from and whether it is still recommended, and can be marked **Já ouvi** (Already
  listened).
- **Aparência** (Appearance), in the settings: **Sistema** (System), **Claro** (Light) or
  **Escuro** (Dark) mode, and nine color themes: Garimpo, Tokyo Night, Dracula, Catppuccin, Nord,
  Gruvbox, Solarized, Rosé Pine and One Dark/Light. Each has a light and a dark version, and all of
  them meet the minimum contrast for reading (WCAG AA). Your choice is kept when the app is updated.

If the last result is more than a day old when you open the app, it rebuilds the recommendations
and groups by itself. The **Garimpar** (Dig) button does it at any time.

### Coming in the next release

These are already in the `main` branch but **not in v1.3.0**. To try them now,
[run the app from source](#run-from-source).

- **Welcome screen**: type 3 artists you like and get recommendations right away, with no account.
  In v1.3.0 you can do the same by filling in the artist list in the settings.
- **Last.fm with only your username**, in builds that ship with an API key. No key is included in
  the source code yet.
- **Novo** (New) badge and **Novos** (New) filter for artists never recommended to you before.
- **Pouco conhecidos** (Lesser known) filter: artists with fewer than 50,000 fans on Deezer.
- **Não curti** (Not for me): the "×" on a card removes the artist from your recommendations for
  good. You can undo it right away or restore the artist later in the settings.
- **Ouvir em sequência** (Play in sequence), in the **Para você** tab: plays one preview per artist,
  one after the other, and highlights the card. It follows the current filter and search.
- **Progress bar** and loading cards while the app searches, and a system notification when it
  finishes in the background.
- **Keyboard shortcuts**: `/` search · `1` `2` `3` switch tabs · `Space` pause or resume the preview ·
  `N` next artist in the sequence · `Esc` clear the search.
- **Automatic updates** on Windows and AppImage: the app downloads the new version in the background
  and shows **Reiniciar e atualizar** (Restart and update).
- **AUR package** for Arch Linux. It is not on the AUR yet, but you can already
  [build it from this repository](#install).

## Install

- **Windows**: download `Garimpo-Setup-<version>.exe` from the
  [latest release](https://github.com/Lobbyboya/garimpo/releases/latest). The installer is not signed,
  so Windows may show a SmartScreen warning ("More info" → "Run anyway").
- **Linux (any distribution)**: download `Garimpo-<version>.AppImage` from the same page, make it
  executable and open it.
- **Arch Linux / CachyOS**: clone this repository and run `makepkg -si` in
  [`packaging/aur/`](packaging/aur). This installs the `garimpo-bin` package from the published AppImage.

v1.3.0 tells you when there is a new version, but you download and install it yourself. The app
installed through `garimpo-bin` never updates itself, because that is the package manager's job.

### Run from source

You need Node.js.

```bash
npm install   # first time only
npm start
```

## Music sources

Use at least one of these three, in **Configurações** (Settings):

- **Spotify**: sign in with your account and the app reads your top artists (`user-top-read`
  permission).
- **Last.fm** (optional): your username and an API key. A step-by-step guide in the app helps you
  create the key.
- **Your own list** (optional): type a few artists you like. It works without any account.

Similar artists come from Last.fm when it is connected. Otherwise they come from Deezer's "related
artists", which are public and need no account. Most photos come from Deezer.

### Spotify rules you should know

Signing in to Spotify requires a **Client ID**, registered in Spotify's developer dashboard. Since
2026, Spotify has imposed these rules on apps in development mode:

- whoever registers the Client ID needs **Spotify Premium**;
- each Client ID accepts up to **5 accounts**, added under "User Management" in the dashboard.

That is why the app does not come with a Client ID. You create your own (the guide in the app
explains how) or use one from a friend who has added you. Without Premium you can still use Last.fm or
your own list. The redirect address to register is `http://127.0.0.1:48721/callback`.

## Privacy

Your data stays on your computer. The app connects to the internet to query the music services,
load artist photos and previews, and check GitHub for new versions. It can also send usage
statistics, but [only if you agree](#optional-usage-statistics).

Files are kept in `%APPDATA%\garimpo\` on Windows or `~/.config/garimpo/` on Linux, never in the
project folder:

| File | Contents |
|---|---|
| `config.json` | Last.fm username and key, Spotify Client ID and login, your artist list, appearance |
| `cache.json` | The last result |
| `salvos.json` | Saved artists |
| `telemetria.json` | Your choice about statistics and the queue of events to send |
| `dispensados.json` | Artists you dismissed (next release) |
| `historico.json` | Names of artists already recommended, used for the **Novo** badge (next release) |

Settings are written safely, so the file is never left half-written, and the previous version is
kept in `config.json.bak`. If the file gets corrupted, the app uses the copy and sets the corrupted
file aside. Spotify tokens are encrypted by the operating system. If the system offers no
encryption, they are saved in `config.json` as plain text.

### Optional usage statistics

**The published v1.3.0 does not collect statistics.** Neither it nor the current source code has a
statistics server configured, so the option does not appear in the app and nothing is sent.

In a build that has a server configured, the app asks once whether you want to send anonymous
statistics. You can change your answer in **Configurações**, which also has **Apagar o que já foi
enviado** (Delete what was already sent).

- **Sent**: the type of use (opening the app, searching, saving, dismissing, previews, tabs, and which
  service a link opens), the sources connected, the period, the number of artists and
  recommendations, how long the search took, the app version, the operating system and a random code
  for the installation.
- **Never sent**: names, emails, accounts, keys or artist names.

## Known limitations

- Spotify's artist search and genres have not been tested with a real account yet.
- Without Spotify and without a Last.fm key there are no genres, so **Curadoria** has no groups.
- **Longo prazo** (Long term) on Last.fm means your entire history, including what you listened to
  years ago.

## Development

[docs/development.md](docs/development.md) covers how recommendations are calculated, the code
structure, tests, themes, installers, the AUR package, the built-in Last.fm key and the statistics
server. The version history is in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
