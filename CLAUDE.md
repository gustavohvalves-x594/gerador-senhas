# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**PASSWD.GEN** — a browser-based password generator with a retro/cyberpunk aesthetic. Single-file, zero dependencies, opens directly in any browser.

## Running the app

Open `index.html` directly in a browser. No build step, no server, no install needed.

## Architecture

Everything lives in `index.html` (~1300 lines):

- **`<style>`** — Design system via CSS custom properties. Two themes (dark/light) toggled via a class on `<body>`. Layout: fixed 360px left sidebar + flexible right content area.
- **`<script>`** — All logic. No modules, no bundler. Key globals: `qty`, `history`, `currentPassword`.

### Core subsystems (all in the `<script>` block)

| Subsystem | How it works |
|---|---|
| Password generation | `crypto.getRandomValues()` — builds a charset from checked options, then picks random indices |
| Strength evaluation | Scores by length + charset diversity → weak / medium / strong / very strong |
| Scramble animation | Reveals password char-by-char via `requestAnimationFrame` |
| History | Array capped at 30 entries, rendered into the history panel |
| Theme | Toggled with a class on `<body>`, persisted via `localStorage` |
| Copy | Clipboard API with `execCommand('copy')` fallback |
| Toast | Lightweight notification injected into the DOM, auto-removed |

### Fonts (loaded from Google Fonts)
- `VT323` — headings/logo
- `Share Tech Mono` — password display
- `Rajdhani` — UI controls
