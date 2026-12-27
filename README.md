# SuppleRhino Apps

Directory site for the apps and projects by SuppleRhino, served with GitHub Pages at https://supplerhino.github.io/

## Pages

- `index.html` — app directory, grouped by project:
  - **WoW Companion** — SuppleCompanion, HostSuppleCompanion and Remote Supple Companion (Windows and Android)
  - **Whiskey Tracker** — UpperCask for Android
  It lists every app with current download links, release notes links and repositories.
- `wow-companion.html` — full WoW Companion page with downloads, setup guide, troubleshooting and repositories.

## Download links and versions

Download buttons use the `releases/latest/download` paths for fixed asset names, or explicit fallback version URLs. A small script on each page asks the GitHub API for the latest release of each repo and updates version badges and download links. Static links remain in place if the API is rate limited or unavailable.

- `data-repo-version="RepoName"` — version badge
- `data-latest-asset="RepoName"` with `data-asset-name`, or `data-asset-prefix` + `data-asset-suffix` — download link updated from the latest release

Update the static fallback versions and download links when a repo changes release asset names or adds a major feature. New apps can be added under their project section on `index.html` with a matching release lookup in the page script.

## Assets

- `assets/brand/` — project icons and logos (`companion-icon.png`, `supple-forever-logo.png`, `uppercask-seal.svg`, `uppercask-icon.png`, `site-mark.svg`, `site-icon.png`)
- `assets/` — shared styles (`ui.css`, `site.css`, `directory.css`), self-hosted fonts and interface art
