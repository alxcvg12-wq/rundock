# RunDock

Local-first interactive Markdown runbook and checklist runner. Drop in any `.md` file with `{{VARIABLES}}`, checkboxes, and code blocks to get an executable step-by-step workflow with zero login, zero backend, and zero tracking.

**[Live Demo](https://alxcvg12-wq.github.io/rundock/)** · [Source on GitHub](https://github.com/alxcvg12-wq/rundock)

## Features
- **Live variable substitution:** Edit `{{VARIABLE_NAME}}` once and watch every prose snippet, link, and code block update in real time.
- **Interactive execution:** Collapsible sections, progress bars, Focus Mode (`Crosshair`), one-click copy of interpolated commands, and keyboard shortcuts (`/` search, `Ctrl/⌘+Enter` complete next step).
- **Dual mode & local persistence:** Switch between Run, Split, and Markdown modes. Drag and drop `.md` or `.rundock.json` files. Print or save interpolated runbooks as PDF. State persists in `localStorage`.
- **5 built-in starter templates:** Open-Source Release, New Laptop Setup, Freelance Client Onboarding, Production Incident Triage, and Apartment Move Checklist.

## Quick Start
Open `index.html` directly in any modern browser, or enable **GitHub Pages** on the `main` branch.

## Security
- Zero API keys, tokens, telemetry, or backend storage.
- All Markdown and variable values are escaped via `escapeHtml()` and URLs validated via `sanitizeUrl()`.
- See `SECURITY.md` for reporting guidance.

## License
MIT License — see `LICENSE`.
