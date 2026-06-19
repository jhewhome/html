# AGENTS.md

## Cursor Cloud specific instructions

This repository is a fully static website (the MDN "Getting started with the Web" tutorial): plain HTML, CSS, and vanilla JS with no build system, package manager, lockfile, dependencies, tests, or linter.

### Services
- Single service: a static web site (`index.html`, `selector-example.html`, `styles/`, `scripts/`, `images/`).

### Run (development)
- Serve the files over HTTP from the repo root: `python3 -m http.server 8000`, then open `http://localhost:8000/index.html`.
- Opening the HTML files via `file://` mostly works, but serving over HTTP is preferred (`localStorage` and relative asset paths behave consistently).

### Lint / test / build
- None exist. There is nothing to lint, test, or build. Skip these steps; verify changes by loading the page in a browser.

### Behavior notes (non-obvious)
- On first load `scripts/main.js` shows a blocking `prompt()` asking for a name and stores it in `localStorage` under the key `name`; the `<h1>` then reads "Mozilla is cool, &lt;name&gt;". To re-see the initial prompt, clear `localStorage` (e.g. `localStorage.removeItem("name")`) or use the "Change user" button.
- Clicking the Firefox logo toggles its `src` between `images/firefox-icon.png` and `images/firefox2.png`.
