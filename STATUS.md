# STATUS

## What was built

A beginner-friendly manual for running local AI entirely on your own computer, produced by **Asdale Dynamics, LLC**.

Contents:
- `docs/` — Markdown manual: intro, installing Ollama, picking a model, chatting offline, printable setup checklist, FAQ.
- `site/` — Static HTML mirror of the manual (6 pages) with `assets/css/style.css` (screen) and `assets/css/print.css` (print). No build step required; open `site/index.html` in any browser.
- `README.md` — project overview, quick start, credits Asdale Dynamics, LLC.
- `LICENSE` — MIT License, copyright line exactly `Copyright (c) 2026 Asdale Dynamics, LLC`.

No account, no API keys, no secrets, no personal data. No `.github/workflows` files. No remote repos.

## How to run it

- Markdown: read any file in `docs/` with a Markdown viewer or text editor.
- HTML site: open `site/index.html` in a web browser. Navigate between pages with the top menu. Use browser Print on `printable-checklist.html` for a printable checklist (print styles applied).
- The guide is documentation only; there is nothing to compile or install. The actual AI software (Ollama) is downloaded separately by the user from https://ollama.com as described in the manual.

## Verification results

- HTML tag structure validated for all 6 pages in `site/` — all OK (custom tag-matching parser). One mismatch found and fixed in `site/install-ollama.html` (`</ol>` closing a `<pre>` block).
- CSS brace balance verified for `style.css` (42/42) and `print.css` (24/24).
- LICENSE copyright line confirmed exactly: `Copyright (c) 2026 Asdale Dynamics, LLC`.
- README credits Asdale Dynamics, LLC in multiple places.
- Git initialized and committed (root commit `14737ef`). No remote configured, nothing pushed.

Note: The manual instructs the user to install Ollama and download models locally; this could not be end-to-end tested here because Ollama and model downloads require network access and user installation. Verification covers the documentation/site files only.

## Known gaps

- Ollama install and model downloads were not exercised end-to-end (requires the user to install Ollama separately).
- No automated test suite or lint configuration included (static documentation site).
- No JavaScript (intentional; site is pure HTML/CSS).
- `site/assets/js/` directory is empty (reserved for future optional interactivity).
