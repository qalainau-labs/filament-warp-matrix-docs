# Changelog

All notable changes to `qalainau/filament-warp-matrix` are documented here.

## [Unreleased]

## [1.2.0] - 2026-12-03

### Added

- When Warp Audit is installed, saving the matrix is recorded as one named operation (`warp-matrix.save`) instead of many separate changes.

## [1.1.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.0.2] - 2026-11-28

### Fixed

- Pasting into checkbox cells reads full-width values typed with a Japanese input method (`ＹＥＳ`, `ＴＲＵＥ`, `ＦＡＬＳＥ`, `１`, `０`, `Ｘ`). Before, they were skipped as not a checkbox value. Every value that was read before gives the same result, and select cells still match keys and labels exactly as before.
- The two darkest steps of `heatmap()` are readable in every panel color: their white text sat on a mix of the color's 500 shade and the cell background, which was too light (a contrast of 2.2:1, and 2.0:1 with an Amber panel). They now use the color's 700 and 800 shades, which keep white text above 4.5:1 for every Filament color, in light and dark mode. The three lighter steps are unchanged.
- Text drawn in the panel's primary color (the crossed row and column headers, the copy and header buttons on hover, and the check marks of read-only checkbox tables) uses the 700 shade instead of 600, so it stays readable with Amber, Yellow, Green or Lime panels. Outlines and borders keep the 600 shade.

## [1.0.1] - 2026-11-24

### Fixed

- Pasting into checkbox cells reads yes / no in all 10 interface languages and the TRUE / FALSE that a localized Excel copies (`WAHR` / `FALSCH`, `VRAI` / `FAUX`, `VERDADERO` / `FALSO`, …), in any letter case and Unicode form. Before, only English words and marks were read, and the other cells were skipped. Words that were read before are read the same way.

## [1.0.0] - 2026-11-20

### Added

- **`Matrix` form field:** a row × column grid with one value where the axes meet — stock by size and color, prices by quantity and customer rank, permissions by role. Saved as `[row key => [column key => value]]` in a JSON column. Keys of axes that were removed are kept unless `pruneUnknownKeys()`.
- **Axes:** `rows()` and `columns()` from arrays, nested arrays (groups with a two-level header), collections, queries, relationships, model classes (`label`, `key`, `group`, `description`) or closures that follow other fields with `Get`. Axes made from models are limited to the current tenant (`scopeAxesToTenant(false)` to stop it). `rowHeaderLabel()` and `emptyStateText()`.
- **Cells:** `numeric()` (decimals, `min`, `max`, typed and pasted the way the language writes numbers), `text()`, `checkbox()` and `select()`, with `prefix()`, `suffix()`, `cellPlaceholder()`, `cellWidth()` and `maxHeight()`.
- **Checkbox grids:** `bulkToggleable()` (click a heading to check a whole row or column) and `exclusivePerRow()` / `exclusivePerColumn()`.
- **Cells that can't be typed in, and combinations that don't exist:** `disabledCells()` keeps the stored value, and the server does not accept a change; `hiddenCells()` are never read, saved or counted.
- **Totals:** `totals()`, `totalsUsing()` (sum, average, count, min, max) and `totalLabel()`, updated as people type.
- **Row and column keys with dots** (`products.view`) work everywhere. While the value is on the Livewire component, the keys are written with `.` as `~d` and `~` as `~t`, so that the browser's changes reach the right cell; what is saved and what `getState()` returns use the keys as they are. `decodeState()` turns the live state of `afterStateUpdated()` or `$get()` back.
- **Typing aids:** keyboard movement, pasting a range from Excel or Google Sheets (with a count of what was left out), a *Copy table* button, filling a row, a column or the whole table with one value, and highlighting of the row and column you are in. Each can be turned off with `keyboardNavigation()`, `pasteable()`, `copyable()` and `fillable()`.
- **One row per cell:** `relationship()` saves to a `HasMany` or `MorphMany` relationship — one row per cell, in one transaction, only the cells that changed, through Eloquent models. `mutateCellDataUsing()` adds attributes to new rows, and `modifyQueryUsing` narrows the rows.
- **`MatrixStore` and `MatrixSaveResult`:** read and write cell rows from a page without a record (a settings page, role × permission), and `Matrix::store()` / `saveToStore()` to connect it to the field. Tenant-aware (`scopeToTenant()`).
- **Validation:** the cell type is checked on the server, plus `required()` and `cellRules()`. Cells with a problem get a red border, and the message names the cell ("M × Red: enter 0 or more.").
- **`MatrixEntry`:** the same table read-only for infolists, with totals calculated on the server, `cellColor()`, `heatmap()` and `emptyCellText()`.
- On a narrow screen, a soft shadow on the edge of the table shows that it scrolls sideways (form field and `MatrixEntry`, light and dark).
- Works in resource forms, action modals, `Repeater` items, `Wizard` steps and tabs.
- Laravel Boost guidelines and skill (`warp-matrix-development`).
- The interface in English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese (simplified and traditional).
