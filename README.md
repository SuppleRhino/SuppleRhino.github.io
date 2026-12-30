# SuppleRhino Apps

Directory site for the apps and projects by SuppleRhino, served with GitHub Pages at https://supplerhino.github.io/

## Pages

- `index.html`: quiet Bauhaus-style app index. Three project tiles, each designed in the visual language of its app:
  - **WoW Tools and Add Ons**: dark slate, restrained gold and LifeCraft lettering; links to `wow-tools.html`
  - **UpperCask (Whiskey Tracker)**: oak staves, cream label and Rye lettering; links to `uppercask.html`
  - **WhichWatch (Watch rotation log)**: pale Mint Dial, porcelain-dial emblem, Module 7 type and small watch tiles; links to `whichwatch.html`
- `wow-tools.html`: single page for all **WoW Tools and Add Ons**: Companion downloads, the SuppleStonks add-on download and first-scan steps, which download to pick, setup guide, troubleshooting and repositories.
- `wow-companion.html`: redirect to `wow-tools.html` so older links keep working.
- `uppercask.html`: full UpperCask page with capabilities, screenshots, how to use, required vs optional fields, privacy and backups, accessibility and APK download.
- `whichwatch.html`: full WhichWatch page with capabilities, bezel marker key, screenshots in three themes, how to use, privacy and backups, accessibility and APK download.

## Design

- **Index:** restrained Bauhaus / German modernist direction (Sternglas and Junghans references), with warm paper, black ink, spare primary-colour accents, clear grid, geometric sans typography and plain links. Set in **Jost**.
- **Project tiles:** each tile previews its app's own design language. The WoW Tools and Add Ons tile uses dark slate, gold accents, Marcellus/Cinzel and LifeCraft lettering. The UpperCask tile uses oak, cream label stock, copper, the cask seal and Rye/Alegreya typography. The WhichWatch tile spans the row below them in Mint Dial: pale mint screen (`#CAF7E2`), Deep Petrol ink (`#114B5F`), Gold selection (`#FCBF49`), Plum accents (`#7F557D`), Module 7 type and four sample watch tiles.
- **Drill-down pages:** carry the same calm treatment into each app's own visual language, with simple buttons, plain links and real app screenshots instead of ornamental frames.

Fonts are self-hosted under the SIL Open Font License; licence texts are in `licenses/` (Jost, Rye, Alegreya, Alegreya Sans, Michroma, M PLUS 1, Departure Mono, DSEG7). Marcellus, Cinzel, JetBrains Mono and Alegreya Sans web subsets are in `assets/fonts.css`.

## Download links and versions

- `wow-tools.html` asks the GitHub API for the latest release of `HostSuppleCompanion`, `SuppleCompanionClient` and `SuppleStonks`, then updates version badges (`data-repo-version`) and download links (`data-latest-asset`).
- `uppercask.html` does the same for `UpperCask` using the `UpperCask-v*.apk` asset prefix/suffix.
- `whichwatch.html` does the same for `WhichWatch` using the `WhichWatch-v*.apk` asset prefix/suffix (latest release v0.1.0).
- Static fallback links remain in place if the API is rate limited or unavailable.

Update the static fallback versions and download links when a repo changes release asset names or adds a major feature.

## Assets

- `assets/brand/`: project icons and logos (`companion-icon.png`, `supple-forever-logo.png`, `uppercask-icon.png`, `uppercask-seal.svg`, `whichwatch-icon.png`, `whichwatch-icon.svg`, `whichwatch-mark.svg`, `site-mark.svg`, `site-icon.png`)
- `assets/uppercask/`: app screenshots used on `uppercask.html`
- `assets/whichwatch/`: app screenshots used on `whichwatch.html` (Today, Collection, Summary, Add a watch in Mint Dial, Deep Petrol and Rally Chrono)
- `assets/fonts/`: Jost, UpperCask and WhichWatch font files (`assets/fonts/whichwatch/` holds the Latin-subset Module 7 files)
- `assets/`: page styles (`bauhaus.css` for the index, `wow-page.css` for the WoW page, `uppercask.css` for the UpperCask page, `whichwatch.css` for the WhichWatch page) and self-hosted fonts (`fonts.css`)
