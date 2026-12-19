# Changelog

## v1.1.1 — 2026-12-19

### Fixed
- Fixed code block **copy** buttons returning empty text (`closest('div.rounded-md')` matched nothing inside `<article>` cards; now targets `.surface-code`).
- Fixed duplicate `style` attribute on `#progress-bar`.
- Fixed `#toast-container` selector in `@media print` and improved print styling for light backgrounds, variable pills, and section page breaks.
- Replaced invalid Tailwind v3 utility classes (`backdrop-blur-xs`, `shadow-xs`, `py-0.2`) with valid equivalents (`backdrop-blur-sm`, `shadow-sm`, `py-0.5`).
- Added proper padding, surface background, and borders to plain bullets and paragraphs inside section cards so they no longer sit on top of the vertical step rail.
- Removed double bottom border on collapsed sections and added `aria-expanded` to section toggle buttons.
- Fixed trailing hyphens in exported filenames via a shared `slugify()` helper.
- Fixed mobile mode buttons being overwritten with desktop padding classes.
- Guarded `Ctrl/⌘+Enter` when a modal is open, closed the mobile sidebar on `Escape`, and only opened the mobile drawer on `/` below `1024px`.

### Improved
- Clicking outside any modal backdrop now closes it.
- Synced `<meta name="theme-color">` with the active light/dark theme.

## v1.1.0 — 2026-12-19

### Added
- **Print / Save PDF support:** Clean `@media print` stylesheet and header **Print** button so any interpolated runbook prints cleanly without navigation chrome.

### Fixed
- Fixed broken mobile sidebar slide-in/out and search icon centering caused by malformed transform utility classes (`-tranneutral-*` → `-translate-*`).
- Removed leftover `indigo-*` classes from light mode badge, export tiles, and active Focus button so both themes stay consistent with the warm carbon/amber palette.
- Removed conflicting duplicate `dark:border-*` classes on Share/Export cards.

## v1.0.0 — 2026-12-18
- Initial local-first interactive Markdown runbook runner release with live `{{VARIABLE}}` substitution, dual Run/Split/Markdown modes, Focus Mode, 5 starter templates, and local persistence.
