# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-03

### Fixed
- Wrapped AMD `js_call_amd` arguments in `field.class.php` so `converter.js` `init(config)` receives a single configuration object.
- Fixed `profile_field_hijridate::edit_validate_field()` uniqueness check to pass canonical `YYYY-MM-DD` string to `parent::edit_validate_field()`.
- Eliminated N+1 database queries in `user_observer::process_user_sync()` and `cli/backfill.php` using bulk pre-fetching, `insert_records()`, and batched SQL updates.
- Included field `shortname` in Privacy API export subcontext so multiple Hijri date fields export without overwriting each other.

### Changed
- Included unit tests (`tests/`) in release archives via `.gitattributes` and removed stale `PLAN.md` reference.
- Replaced LaTeX symbols in `README.md` with plain Unicode for clean rendering on GitHub and Moodle.org.

## [1.0.0] - 2026-09-25

### Added
- Native Moodle user profile field for Saudi Umm al-Qura Hijri calendar dates (`profilefield_hijridate`).
- Astronomical calculation engine using native PHP `IntlDateFormatter` (`islamic-umalqura`).
- Three operating modes:
  - Mode 0: Manual selection only.
  - Mode 1: Auto-convert from Gregorian date with editable override.
  - Mode 2: Auto-convert and lock (read-only derived field).
- Client-side real-time AMD auto-converter (`amd/src/converter.js`) with minified bundle and sourcemap.
- Event-driven automatic synchronization for `user_created` and `user_updated` events.
- Complete GDPR / Privacy API implementation (`\profilefield_hijridate\privacy\provider`).
- Administrative CLI backfill tool (`cli/backfill.php`).
- Unit test suite (`tests/umalqura_test.php`).
- Full English and Arabic localization (`lang/en` and `lang/ar`).
