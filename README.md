# Script Launcher

A single-page tool for loading a remote JavaScript file into your browser.

**Live site:** https://prothe92.github.io/SpOrKsArEtAsTy/

## What it does

- **Run script** — downloads the file at the URL you paste and evaluates it in the page.
- **Install as userscript** — downloads the file wrapped in a `==UserScript==` header so
  Tampermonkey or Violentmonkey can install it.

## Usage

1. Paste the raw URL of a `.js` file (for example a `raw.githubusercontent.com` link).
2. Click **Run script** to execute it here, or **Install as userscript** to save it for a
   userscript manager.

Open the browser console (F12) to see anything the script logs.

## Limitations

- The URL must allow cross-origin requests. Raw GitHub links do; many other hosts don't.
- Running untrusted code executes it with this page's permissions. Only paste URLs you trust.
