# Changelog

## v1.1.0 — 2026-12-19

### Added
- **Print / Save PDF support:** Clean `@media print` stylesheet and header **Print** button so any interpolated runbook prints cleanly without navigation chrome.

### Fixed
- Fixed broken mobile sidebar slide-in/out and search icon centering caused by malformed transform utility classes (`-tranneutral-*` → `-translate-*`).
- Removed leftover `indigo-*` classes from light mode badge, export tiles, and active Focus button so both themes stay consistent with the warm carbon/amber palette.
- Removed conflicting duplicate `dark:border-*` classes on Share/Export cards.

## v1.0.0 — 2026-12-18
- Initial local-first interactive Markdown runbook runner release with live `{{VARIABLE}}` substitution, dual Run/Split/Markdown modes, Focus Mode, 5 starter templates, and local persistence.
