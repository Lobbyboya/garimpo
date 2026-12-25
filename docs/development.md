# Development

Notes for people who work on Garimpo or distribute it. For what the app does and how to install it,
see the [README](../README.md). The code, its comments and the interface are in Brazilian Portuguese.

- [Run and test](#run-and-test)
- [How recommendations are calculated](#how-recommendations-are-calculated)
- [Code structure](#code-structure)
- [Technical notes](#technical-notes)
- [Themes](#themes)
- [Built-in Last.fm key](#built-in-lastfm-key)
- [Installers and icon](#installers-and-icon)
- [Publishing a release](#publishing-a-release)
- [Publishing to the AUR](#publishing-to-the-aur)
- [Usage statistics with Supabase](#usage-statistics-with-supabase)

## Run and test

You need Node.js.

```bash
npm install   # first time only
npm start     # open the app
npm test      # run the tests
```

There are 41 tests, written with `node:test` and no extra dependencies. They use a fake Electron and
a fake `fetch` (in [`test/ajuda/`](../test/ajuda)), so they don't open the app or access the internet.
GitHub Actions runs them on every push to `main`, on every pull request and before each release.

## How recommendations are calculated

1. Each artist you listen to becomes a "seed" with a weight from 0 to 1. On Last.fm it is the
   artist's scrobbles ÷ the scrobbles of your most-played artist. On Spotify it is the position in the
   ranking, because Spotify does not provide play counts. Artists from your own list get 0.8.
2. The app finds similar artists for the N strongest seeds. They come from Last.fm when it is
   connected; otherwise from Deezer's "related artists", which only have an order, so the weight goes
   down with the position.
3. Each similar artist adds up `similarity × seed weight`. Artists you already listen to are left out.
   So are the ones you dismissed (coming in the next release).
4. The results are completed with Spotify links, genres (from Spotify, then Last.fm tags), photos and
   Deezer fan counts (fan counts are coming in the next release).

### Taste groups (Curadoria)

The **Curadoria** (Curation) tab organizes the recommendations by your taste groups. Nothing is fixed:

- Groups come from the genres of the artists you listen to most (Spotify genres or, when those are
  missing, Last.fm tags). The app takes the genre with the most weight among your artists, groups the
  ones that have it and repeats, up to 5 groups. The rest go to **Outros** (Others).
- Each recommendation goes into the group of the artist of yours that contributed most to it, and shows
  its own genre.
- With Spotify connected, the link opens the artist's page directly. Without it, the link opens a search.
- When the app opens and the last result is more than a day old, everything is rebuilt automatically, so
  groups and recommendations follow what you have been listening to.

## Code structure

The code is separated into layers, with no circular dependencies. From `main/` to `comum/`, each layer
only uses the ones that come after it in this list:

```
src/
├── main/            Electron main process (the only one that talks to the interface)
│   ├── index.js         app life cycle (entry point)
│   ├── ipc.js           channels to the interface; only passes calls to the modules below
│   ├── janela.js        the window
│   ├── aparencia.js     applies the light or dark mode
│   ├── links.js         external links (only https and known sites)
│   ├── contas.js        Spotify login and Last.fm key
│   ├── recomendacoes.js Garimpar: sources from the config, cache and usage statistics
│   ├── previas.js       30-second previews, checked before they reach the interface
│   ├── atualizacoes.js  new version on GitHub and which installer to offer
│   ├── autoatualizacao.js automatic updates on Windows and AppImage (next release)
│   └── telemetria.js    optional usage statistics (local queue and sending)
├── recomendacao/    the algorithm, without Electron: takes the sources, returns the recommendations
│   ├── index.js         puts the steps together
│   ├── sementes.js      1. what the person listens to becomes weighted seeds
│   ├── similares.js     2. similar artists for each seed, and scoring
│   ├── enriquecer.js    3. Spotify link, genre and photo
│   ├── agrupar.js       taste groups for Curadoria
│   └── tags.js          tag and genre cleanup
├── dados/           what is saved on the computer
│   ├── arquivos.js      data folder
│   ├── config.js        config.json
│   ├── salvos.js        salvos.json
│   ├── dispensados.js   dispensados.json (next release)
│   ├── historico.js     historico.json (next release)
│   └── segredos.js      tokens encrypted by the system
├── servicos/        clients for the external APIs (HTTP only, no app state)
│   ├── spotify.js, spotify-login.js, lastfm.js, deezer.js, github.js, supabase.js
├── comum/           utilities with no dependencies: texto, rede, json, lotes, versao
├── preload.js       safe bridge between the interface and the main process
└── renderer/        interface (HTML, CSS and JS modules)
    └── js/              app.js connects everything; one module per screen or subject
```

## Technical notes

- **Data safety**: the config is written atomically (temporary file, then rename) with a `.bak` copy. A
  corrupted file is recovered from the backup and set aside, never silently overwritten. OAuth tokens
  are encrypted with the operating system (`safeStorage`) when it is available, and a locked keyring
  never deletes the login.
- **Robustness**: only one instance runs at a time (two instances used to overwrite each other's config
  and invalidate Spotify's rotating refresh tokens). Network calls have timeouts. Without internet, the
  app keeps the previous results instead of saving an empty list.
- **Security**: context isolation and a sandboxed renderer, a strict Content Security Policy, an allow
  list for external links, no navigation inside the app (a dropped HTML file is not loaded with access
  to the preload bridge), and validation of what crosses the IPC boundary.
- **Spotify login** uses Authorization Code with PKCE through a temporary loopback server, so the app
  has no client secret.

## Themes

To add or adjust a theme:

1. Edit the palettes in [`scripts/gerar-temas.py`](../scripts/gerar-temas.py).
2. Run `python3 scripts/gerar-temas.py`, which generates `src/renderer/temas.css`.
3. Add the name in [`src/renderer/js/aparencia.js`](../src/renderer/js/aparencia.js).

## Built-in Last.fm key

*Coming in the next release.* With a built-in key, people only type their Last.fm username. The
constant is currently empty, so everyone needs their own key until you fill it in.

Create a key at https://www.last.fm/api/account/create with your account (name "Garimpo", empty
callbacks) and paste the **API key** into `LASTFM_CHAVE_PADRAO`, in
[`src/dados/config.js`](../src/dados/config.js). The key belongs to the application and the app only
reads public data, so it can be shipped in the installer. The *Shared secret* is not used and must not
be pasted. To test without editing the code:

```bash
GARIMPO_LASTFM_CHAVE=... npm start
```

## Installers and icon

- `npm run instalador`: generates `dist/Garimpo-Setup-<version>.exe`, which installs the app and
  creates shortcuts on the desktop and in the Start menu. The installer is not signed, so Windows may
  show a SmartScreen warning.
- `npm run instalador:linux`: generates `dist/Garimpo-<version>.AppImage`.
- `npm run icone`: regenerates `build/icon.png` and `build/icon.ico` from `build/icon.svg`.
- [`build/identidade-visual.html`](../build/identidade-visual.html): the app's icon, colors and
  typography.

## Publishing a release

Update [CHANGELOG.md](../CHANGELOG.md), run `npm version minor` (or `patch`/`major`) and
`git push origin main --tags`. The version tag starts the
[release workflow](../.github/workflows/release.yml), which runs the tests, builds the Windows
installer and the AppImage, and publishes the release.

The release notes are the text under that version's heading in the changelog. The workflow looks for
`## [1.2.3]`, so keep that format.

## Publishing to the AUR

`garimpo-bin` is not on the AUR yet. The package files are in [`packaging/aur/`](../packaging/aur).

1. Create an account at https://aur.archlinux.org and add your SSH key to it.
2. Change the email in the `Maintainer` line of `packaging/aur/PKGBUILD`.
3. Run `git clone ssh://aur@aur.archlinux.org/garimpo-bin.git`, copy `PKGBUILD`, `.SRCINFO` and
   `garimpo.desktop` into it, then commit and push.

For each new version, change `pkgver`, set `pkgrel=1` again, and run `updpkgsums` and
`makepkg --printsrcinfo > .SRCINFO`.

## Usage statistics with Supabase

The statistics are opt-in and anonymous. The [README](../README.md#optional-usage-statistics) lists what
is sent. The app only sends fields from an allow list, and the public key can only insert valid events
and delete the ones from its own installation (row-level security and a database function).

To receive the statistics (administrator):

1. Create a project on [Supabase](https://supabase.com) and run
   [`supabase/telemetria.sql`](../supabase/telemetria.sql) in the SQL Editor.
2. In Project Settings > API, copy the project URL and the **publishable** key (or the "anon" one).
   Never use the `secret`/`service_role` key.
3. Paste both into `URL_PROJETO` and `CHAVE`, at the top of
   [`src/servicos/supabase.js`](../src/servicos/supabase.js), and build a new version. Without them the
   option does not even appear in the app.
4. See the numbers in the SQL Editor, for example `select * from estatisticas.ativos_por_dia;`. There
   are also `ativos_por_semana`, `recursos_30_dias`, `fontes_e_motor`, `versoes` and `retencao`.

To test without building a version:

```bash
GARIMPO_SUPABASE_URL=... GARIMPO_SUPABASE_CHAVE=... npm start
```
