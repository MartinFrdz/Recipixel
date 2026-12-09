# Recipixel — Changelog

Record every future update here: version, date, changes, database migrations, validation and known limitations. Use patch versions for fixes and minor versions for features; major versions for substantial changes. Never include recipe formulas, credentials or private staff information.

## V7.0 — 2026-12-09

### Added and improved
- Structured New Recipe and Edit Recipe forms with ingredient groups, live group totals, numbered mixing and method steps, optional method timers and photo preview.
- Redesigned Excel section with search, recipe count and individual CSV exports.
- Redesigned Admin navigation and staff access controls.
- Production dashboard with shared batches, progress, history and recipe timers.
- Custom timers, updated navigation, startup and loading animations.
- Milk Buns product quantity calculator and scoring illustrations.
- Feedback form with optional photo attachments in the interface.
- Updated displayed version to V7.0.

### Validation and limitations
- Recent editor and Excel changes passed JavaScript syntax validation; device and save-flow testing remains pending.
- Text-only feedback confirmed working by user. Photo delivery requires an Edge Function update and testing.
- Bakery shared employee account and username login are planned, not implemented.
- Original Excel import and remaining recipe data are pending. Current export remains CSV.
- Custom standalone timers remain local to the device.
- This entry consolidates recent changes retrospectively; it is not an exhaustive reconstruction of every earlier release.
