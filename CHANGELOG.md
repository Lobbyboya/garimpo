# Changelog

All notable changes to Garimpo. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and versions follow [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`.

When a version is published, the text of its section becomes the release notes on GitHub.

## [Unreleased]

### Added
- Welcome screen: name 3 artists you like and get recommendations right away, with no account.
- Last.fm with only your username, when the app ships with a built-in API key.
- **Novo** (New) badge on artists never recommended before, and a **Pouco conhecidos** (Lesser known)
  filter (fewer than 50,000 fans on Deezer) for digging deeper.
- **Não curti** (Not for me) button: removes the artist from the recommendations for good, with
  **Desfazer** (Undo) and a list to restore from.
- **Ouvir em sequência** (Play in sequence): a 30-second preview of each artist in the list, one after
  the other.
- Progress bar and loading cards while **Garimpar** (Dig) runs, and a notification when it finishes in
  the background.
- Keyboard shortcuts: `/` search, `1`–`3` tabs, `Space` pause, `N` next, `Esc` clear the search.
- Automatic updates on Windows and AppImage (**Reiniciar e atualizar**, Restart and update).
- AUR package (Arch Linux).

### Fixed
- **Curadoria** (Curation) now has groups even when you only use the artist list.

### Internal
- 41 automated tests running on GitHub on every push; a release only goes out if they pass.
- English README and updated screenshots.

## [1.3.0] - 2026-11-17

### Added
- Appearance: System, Light or Dark mode, and color themes (Garimpo, Tokyo Night, Dracula,
  Catppuccin, Nord, Gruvbox, Solarized, Rosé Pine and One Dark/Light), all with a light and a dark version.
- Linux installer (AppImage), in addition to the Windows one.

### Fixed
- Keys and logins are no longer lost: the settings are saved safely, with a backup copy, and the
  Spotify login is not deleted when the system keyring is locked.
- Only one Garimpo window opens at a time (two copies writing the same settings caused data loss).
- Without internet, **Garimpar** (Dig) shows a warning and keeps the previous recommendations instead
  of deleting them.
- Artists that share a name (like "Air") now match the right artist on Deezer.
- Files dragged onto the window no longer open inside the app.
- Clearer error messages when there is no connection.

### Internal
- Code reorganized into layers (`main`, `recomendacao`, `dados`, `servicos`, `comum`) and interface
  split into modules.

## [1.2.0] - 2026-11-17

### Added
- New interface, with a sidebar, warm tones and serif headings.
- **Salvos** (Saved) tab: keep artists to listen to later, mark them **Já ouvi** (Already listened) and
  see whether they are still recommended.
- 30-second previews of each artist's top tracks (Deezer).
- New version notice, with a manual check in the settings.
- Anonymous, optional usage statistics, with an option to delete what was already sent.

### Fixed
- The Spotify login can be canceled, and network calls have a time limit.

## [1.0.0] - 2026-11-13

### Added
- First version: artist recommendations from Spotify, Last.fm or a list you type, with the
  **Curadoria** (Curation) tab organized by your taste groups.
- Windows installer.

[1.3.0]: https://github.com/Lobbyboya/garimpo/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/Lobbyboya/garimpo/compare/v1.0.0...v1.2.0
[1.0.0]: https://github.com/Lobbyboya/garimpo/releases/tag/v1.0.0
