# Changelog

All notable changes to `juaniquillo/table-component-action` are documented here.

## [0.3.1] - 2026-12-25

- Require `juaniquillo/crud-assistant ^0.4.0` (constraint-only; no API changes).

## [0.3.0] - 2026-12-24

- **Breaking:** require PHP `^8.4` (PHP 8.3 is no longer supported).
- **Breaking:** require `juaniquillo/laravel-backend-component ^0.13.0`.
- Modernize the source with Rector's PHP 8.4 rule set.

## [0.2.0] - 2026-11-18

- Added `TableCellsAction` and `TableCellsRecipe` for rendering table cells.
- Added `TableComponentUtil` for building table parts.
- Added `TableRow::make()` to create row components.
- Added `TableBuilder` and `TableTypes` for assembling complete tables.
- Added a Laravel Boost skill.
- Raised PHPStan analysis to level 10.
- Allow non-compound components that implement the content and theme contracts
  (for example Flux and Slate components).
