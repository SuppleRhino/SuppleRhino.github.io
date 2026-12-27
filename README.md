# SuppleRhino Apps

Directory site for the apps and projects by SuppleRhino, served with GitHub Pages at https://supplerhino.github.io/

## Pages

- `index.html` — quiet Bauhaus-style app index. Two project tiles, each designed in the visual language of its app:
  - **WoW Companion** — dark slate, restrained gold and LifeCraft lettering; links to `wow-companion.html`
  - **UpperCask (Whiskey Tracker)** — oak staves, cream label and Rye lettering; links to `uppercask.html`
- `wow-companion.html` — full **SuppleRhino's WoW Forever Companion** page: downloads, which download to pick, setup guide, troubleshooting and repositories.
- `uppercask.html` — full UpperCask page: capabilities, screenshots, how to use, required vs optional fields, privacy and backups, accessibility and APK download.

## Design

- **Index:** restrained Bauhaus / German modernist direction (Sternglas and Junghans references) — warm paper, black ink, spare primary-colour accents, clear grid, geometric sans typography and plain links. Set in **Jost**.
- **Project tiles:** each tile previews its app's own design language. The WoW tile uses dark slate, gold accents, Marcellus/Cinzel and LifeCraft lettering. The UpperCask tile uses oak, cream label stock, copper, the cask seal and Rye/Alegreya typography.
- **Drill-down pages:** carry the same calm treatment into each app's own visual language, with simple buttons, plain links and real app screenshots instead of ornamental frames.

Fonts are self-hosted under the SIL Open Font License; licence texts are in `licenses/` (Jost, Rye, Alegreya, Alegreya Sans). Marcellus, Cinzel, JetBrains Mono and Alegreya Sans web subsets are in `assets/fonts.css`.

## Download links and versions

- `wow-companion.html` asks the GitHub API for the latest release of `SuppleCompanion`, `HostSuppleCompanion` and `RemoteSuppleCompanion`, then updates version badges (`data-repo-version`) and download links (`data-latest-asset`).
- `uppercask.html` does the same for `UpperCask` using the `UpperCask-v*.apk` asset prefix/suffix.
- Static fallback links remain in place if the API is rate limited or unavailable.

Update the static fallback versions and download links when a repo changes release asset names or adds a major feature.

## Assets

- `assets/brand/` — project icons and logos (`companion-icon.png`, `supple-forever-logo.png`, `uppercask-icon.png`, `uppercask-seal.svg`, `site-mark.svg`, `site-icon.png`)
- `assets/uppercask/` — app screenshots used on `uppercask.html`
- `assets/fonts/` — Jost and UpperCask font files
- `assets/` — page styles (`bauhaus.css` for the index, `wow-page.css` for the WoW page, `uppercask.css` for the UpperCask page) and self-hosted fonts (`fonts.css`)
