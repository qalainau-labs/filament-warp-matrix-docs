# Changelog

All notable changes to `qalainau/filament-warp-matrix` are documented here.

## [Unreleased]

## [1.4.3] - 2026-12-27

Run `php artisan filament:assets` after this update.

### Fixed

- What you type in a cell while another field is changing the table now stays on screen, and so does the cursor. Before, on a slow server the cell went back to its old value, but the value you had typed was saved.

## [1.4.2] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- Text that a spreadsheet would run as a formula is now copied from the matrix as text, with a `'` in front. Numbers, amounts and units are copied as before, and when you copy a single cell only text that starts with `=` or `@` is changed, and pasting back into Warp gives the original text.

## [1.4.1] - 2026-12-25

### Fixed

- Saving a matrix that was opened earlier (`relationship()` or `store()`) no longer puts back cells a colleague changed: only the cells you changed are written.
- If someone else changed one of your cells to another value, the save is refused with a message naming the cells, nothing is written, and what you typed stays on screen. `MatrixStore::save()` after `load()` on the same instance does the same; to compare across requests, pass the loaded array to the new `usingBase()`.

## [1.4.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.3.0] - 2026-12-05

### Added

- `layers()`: a third axis (store × size × color). Tabs above the table switch between the layers, each with its own values, totals, colors and change marks; one save stores them all. The value becomes `[layer => [row => [column => value]]]`; `relationship()` and `MatrixStore` take a `layer:` column. Validation messages start with the layer's name. Without `layers()` nothing changes.
- `rowTotalMust()` and `columnTotalMust()`: require each row or column total to equal a number, or stay at least / at most a number (a number per row or column with a closure). The total cell turns red and a message under the table says what to change while people type; saving checks the same rules on the server. Empty rows and columns are not checked.
- `changeMarks()`: cells changed since the form was opened get a small triangle, and "12 cells changed" above the table jumps from one to the next. The marks go away when the form is saved (resource pages, `saveToStore()`, your own `resetOn` methods, or `Matrix::markSaved()`), and stay when saving fails.
- `cellColor()` and `heatmap()` on the input `Matrix`, the same as on `MatrixEntry`: `heatmap()` shades the cells as people type; with `cellColor()` the field sends its values 0.4 seconds after typing stops so the server can work out the colors.
- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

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
