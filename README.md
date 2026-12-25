# Warp Matrix

**A row × column input field for Filament v5. Stock by size and color, prices by quantity and customer tier, permissions by role, opening hours by day — one value where two axes meet. Build both axes from arrays or database queries, type numbers, text, checkboxes or choices in every cell, see row and column totals, paste a range from Excel, and save to a JSON column, to one database row per cell, or to a table of your own.**

<a href="https://demo.warpui.com/matrix"><img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-matrix-docs/main/art/live-demo.png" alt="Try the live demo: demo.warpui.com/matrix" width="220"></a>

Fill in the stock of a T-shirt by size and color, paste a block of numbers from a spreadsheet, and tick the permissions of every role — at **[demo.warpui.com/matrix](https://demo.warpui.com/matrix)**. No sign-up needed; the data is reset every hour.

- [What it does](#what-it-does)
- [Installation](#installation)
  - [AI coding assistants (Laravel Boost)](#ai-coding-assistants-laravel-boost)
- [Quick start](#quick-start)
- [Rows and columns](#rows-and-columns)
  - [Arrays and groups](#arrays-and-groups)
  - [Models and queries](#models-and-queries)
  - [Axes that follow other fields](#axes-that-follow-other-fields)
  - [Corner label and empty text](#corner-label-and-empty-text)
- [Cells](#cells)
  - [Checkbox grids](#checkbox-grids)
  - [Cells that can't be typed in, and combinations that don't exist](#cells-that-cant-be-typed-in-and-combinations-that-dont-exist)
- [Totals](#totals)
- [Helping people type](#helping-people-type)
- [Where the values are saved](#where-the-values-are-saved)
  - [A JSON column](#a-json-column)
  - [One row per cell: `relationship()`](#one-row-per-cell-relationship)
  - [A page without a record: `MatrixStore`](#a-page-without-a-record-matrixstore)
- [Validation](#validation)
- [Showing a matrix: `MatrixEntry`](#showing-a-matrix-matrixentry)
- [Where you can put it](#where-you-can-put-it)
- [Size](#size)
- [Multi-tenancy](#multi-tenancy)
- [Security](#security)
- [What it does not do](#what-it-does-not-do)
- [Requirements](#requirements)
- [Support](#support)
- [License](#license)

## What it does

Some values don't belong to one thing but to two: the stock of a *size* in a *color*, the price for a *quantity* at a *customer rank*, whether a *role* may do a *thing*, whether you are open on a *day* in a *time slot*. `Matrix` is one form field that shows these as a table — rows down the side, columns along the top, an input in every cell where they meet.

Filament has pieces that come close, but none of them is this:

| In Filament | Why it is not enough |
| --- | --- |
| `CheckboxList` | One list of yes/no choices. No second axis, no numbers. |
| `Repeater` (table layout) | Every row is an item you add and remove, and every column is a field you write by hand. A 6 × 5 table of stock is 30 fields in code, or rows people have to add themselves. |
| `KeyValue` | One key, one value. |

With `Matrix` the axes come first and are fixed — from an array, or from your `sizes` and `colors` tables — and people fill in the cells where they cross.

| You want… | Use |
| --- | --- |
| A grid of numbers, text, checkboxes or choices in a form | `Matrix` |
| The same grid, read-only, with colors or a heat map | [`MatrixEntry`](#showing-a-matrix-matrixentry) |
| Colors in the grid while people type | [`cellColor()` / `heatmap()`](#colors-while-people-type-cellcolor-and-heatmap) |
| To save one database row per cell (`size_id`, `color_id`, `quantity`) | [`->relationship()`](#one-row-per-cell-relationship) |
| To save to a table from a settings page that has no record | [`MatrixStore`](#a-page-without-a-record-matrixstore) |

**How it differs from other Warp plugins.** Warp Sheet edits a list of records in a spreadsheet-like page, Warp Pivot summarizes records, and Filament's Repeater edits a list where people add and remove lines. Warp Matrix is the field for the opposite case: you already know the rows and the columns, and you fill in where they cross. It does not add or remove rows or columns.

## Installation

```bash
composer config repositories.qalainau composer https://qalainau.privato.pub/composer
composer config --auth http-basic.qalainau.privato.pub "your-email" "your-license-key"

composer require qalainau/filament-warp-matrix
php artisan filament:assets
```

> Run `php artisan filament:assets` again after every update of the package.

That is all. There is nothing to add to your panel, and there is no migration and no config file: the plugin has no tables of its own, the values go into your own columns and tables.

### AI coding assistants (Laravel Boost)

Warp Matrix ships instructions for AI coding assistants such as Claude Code, Cursor and Codex. If your app uses [Laravel Boost](https://laravel.com/docs/boost), the assistant learns from them how the state is shaped, which method does what, and how to test a matrix.

- **Guidelines** (`resources/boost/guidelines/core.md`): a short summary that Boost adds to `CLAUDE.md`, `AGENTS.md` and the other agent files.
- **Skill** `warp-matrix-development` (`resources/boost/skills/`): an example for every part. The assistant loads it when it works on a matrix.

When `php artisan boost:install` asks "Which third-party AI guidelines/skills would you like to install?", select `qalainau/filament-warp-matrix`. To do it without the question, add the package to `boost.json` and run the command again:

```json
{
    "packages": ["qalainau/filament-warp-matrix"]
}
```

```bash
php artisan boost:install --guidelines --skills -n
```

## Quick start

Stock by size and color, saved in a JSON column:

```php
use Qalainau\FilamentWarpMatrix\Forms\Matrix;

Matrix::make('stock')
    ->rows(['s' => 'S', 'm' => 'M', 'l' => 'L'])
    ->columns(['red' => 'Red', 'blue' => 'Blue'])
    ->numeric()
    ->totals()
```

Cast the column to an array on the model:

```php
protected function casts(): array
{
    return ['stock' => 'array'];
}
```

The value is `[row key => [column key => value]]`, and empty cells are left out:

```php
['s' => ['red' => 4, 'blue' => 10], 'm' => ['red' => 7]]
```

The same field with the axes read from the database and one row per cell:

```php
Matrix::make('stocks')
    ->rows(Size::class, label: 'name')
    ->columns(fn () => Color::query()->orderBy('sort'), label: 'name')
    ->relationship('stocks', row: 'size_id', column: 'color_id', value: 'quantity')
    ->numeric(min: 0)
    ->totals()
```

Everything you know from Filament fields still works: `label()`, `hiddenLabel()`, `helperText()`, `hint()`, `required()`, `disabled()`, `default([...])`, `live()`, `afterStateUpdated()`, `columnSpanFull()`, `visible()`. Without `live()`, nothing is sent to the server until the form is saved.

## Rows and columns

`rows()` and `columns()` take the same arguments:

```php
->rows(
    $source,                 // array, Collection, Builder, relationship, model class or Closure
    label: 'name',           // column name or fn (Model $record) => string — needed for models
    key: 'id',               // default: the primary key
    group: 'category',       // column name or Closure — optional
    description: 'fit',      // column name or Closure — optional
)
```

Keys are always compared as strings, so `1` and `'1'` are the same key.

> `columns()` shares its name with Filament's layout method `columns(2)`. On a `Matrix`, an array, Collection, query, model class or Closure sets the column axis; only an integer or `null` is passed on to Filament's layout. To control how wide the field is in the form, use `columnSpan()` / `columnSpanFull()` as usual.

### Arrays and groups

An array is `[key => label]`. A nested array makes groups, in the same shape as the options of a `Select`:

```php
Matrix::make('prices')
    ->rowHeaderLabel('Quantity')
    ->rows(['1' => '1–9', '10' => '10–99', '100' => '100+'])
    ->columns([
        'Retail' => ['retail_a' => 'Standard', 'retail_b' => 'Silver'],
        'Trade'  => ['trade_a' => 'Gold', 'trade_b' => 'Platinum'],
    ])
    ->numeric(decimals: 2)
    ->prefix('$')
```

Groups in `columns()` make a two-level header (the group above, spanning its columns). Groups in `rows()` put a heading row between the groups.

### Models and queries

Pass a model class, an Eloquent query, a relationship, or a collection of models. Give `label` as a column name or a closure:

```php
Matrix::make('stocks')
    ->rows(Size::class, label: 'name')
    ->columns(
        Color::query()->orderBy('sort'),
        label: fn (Color $color) => "{$color->code} {$color->name}",
        group: 'family',
        description: 'note',
    )
```

`group` and `description` take a column name or a closure too. The query runs once per request: the table, the validation and the saving share the result.

For a model class, a query or a relationship, the axis only contains the records of the **current panel tenant** when the model has a tenant ownership relationship (see [Multi-tenancy](#multi-tenancy)). To turn that off:

```php
->rows(Size::class, label: 'name')
->scopeAxesToTenant(false)
```

### Axes that follow other fields

A closure is evaluated on every update, so an axis can follow another field with `Get`. Add `live()` to the field it follows:

```php
Select::make('department')
    ->options(['sales' => 'Sales', 'support' => 'Support'])
    ->live(),

Matrix::make('targets')
    ->columns(fn (Get $get): array => match ($get('department')) {
        'sales' => ['q1' => 'Q1', 'q2' => 'Q2', 'q3' => 'Q3', 'q4' => 'Q4'],
        default => ['h1' => 'First half', 'h2' => 'Second half'],
    })
    ->rows(['alex' => 'Alex', 'sam' => 'Sam'])
```

When the axes change, the table is drawn again — no old values, errors or totals stay behind.

### Corner label and empty text

```php
->rowHeaderLabel('Size')                       // text in the top-left corner (default: empty)
->emptyStateText('Add some sizes first.')      // shown instead of the table when an axis is empty
```

Both take a closure as well. Without `emptyStateText()`, an empty axis shows a translated "There are no rows to show yet." or "There are no columns to show yet.".

### A third axis: `layers()`

Stock is often store × size × color, and prices customer rank × quantity × currency — three axes, not two. Add `layers()` for the third one: a row of tabs appears above the table (one tab per store), and each tab has its own table with its own values, totals, colors and change marks. People switch stores without leaving the form, and one Save stores every store.

```php
// A JSON column cast to array on the model:
Matrix::make('stock')
    ->layers(Store::class, label: 'name')
    ->layerLabel('Store')
    ->rows(Size::class, label: 'name')
    ->columns(Color::class, label: 'name')
    ->numeric();

// One database row per cell:
Matrix::make('stock')
    ->layers(Store::class, label: 'name')
    ->rows(Size::class, label: 'name')
    ->columns(Color::class, label: 'name')
    ->numeric()
    ->relationship('stocks', row: 'size_id', column: 'color_id', value: 'quantity', layer: 'store_id');

$store = MatrixStore::make(Stock::class, row: 'size_id', column: 'color_id', value: 'quantity', layer: 'store_id');
$state = $store->load();
$store->save($state, rows: $sizeIds, columns: $colorIds, layers: $storeIds);

MatrixEntry::make('stock')
    ->layers(Store::class, label: 'name')
    ->rows(Size::class, label: 'name')
    ->columns(Color::class, label: 'name')
    ->relationship('stocks', row: 'size_id', column: 'color_id', value: 'quantity', layer: 'store_id');
```

`layers()` accepts the same sources as `rows()` (arrays, collections, model class names, queries, relations and closures), with `label` and `key`; it does not use groups or descriptions. Model axes are scoped to the current tenant in the same way as rows and columns. `layerLabel()` is optional.

The state is `[layer key => [row key => [column key => value]]]`, for example `['downtown' => ['s' => ['red' => 12]]]`. Empty cells and empty layers are omitted on save. Stored keys outside the current axes stay in JSON unless you call `pruneUnknownKeys()`; unknown keys submitted by the browser are ignored. Relationship saves only touch the supplied layer, row and column axes, in one transaction and one Warp Audit operation. A store's `skip` callback receives `(string $row, string $column, ?string $layer)`.

Cell configuration closures can request the current key by naming a parameter `$layer`, including `hiddenCells()`, `disabledCells()`, `cellRules()`, `cellColor()` and the closures in `rowTotalMust()` / `columnTotalMust()`. `mutateCellDataUsing()` and `modifyQueryUsing()` do not receive this injection. Validation messages start with the layer's label (for example `Downtown: …`), with the five-message limit shared across all layers. The first tab with a validation problem opens automatically.

Adding layers changes existing two-level state to three levels. Migrate existing JSON before enabling it: choose one layer and wrap the old state, for example `$product->stock = ['downtown' => $product->stock]; $product->save();`. Without `layers()`, the state, options, table, saving and validation keep their existing two-axis behavior.

## Cells

One kind of cell per matrix. `numeric()` is the default.

| Method | Value in the state | Cell |
| --- | --- | --- |
| `numeric(int $decimals = 0, $min = null, $max = null)` | `int` (no decimals) or `float`; empty is left out | A right-aligned input. People type and paste numbers the way their language writes them (`1.234,56` in German). Digits are aligned when the cursor leaves the cell. |
| `text(?int $maxLength = null)` | `string` | A text input |
| `checkbox()` | `true`; unchecked is left out | A checkbox. The whole cell is the click target. |
| `select(array\|string\|Closure $options)` | The key of the choice, as a string | A `<select>`. `$options` is an array or an enum class. |

Details for each:

```php
->numeric(decimals: 2, min: 0, max: 10000)
->text(maxLength: 40)
->select(['open' => 'Open', 'closed' => 'Closed', 'appointment' => 'By appointment'])
->select(['open' => 'Open', 'closed' => 'Closed'])->selectablePlaceholder(false) // no empty choice
```

Looks:

```php
->prefix('$')                    // faint text inside the cell; also suffix('pcs')
->cellPlaceholder('0')           // shown in an empty cell
->cellWidth('7rem')              // any CSS length (default 5.5rem, a checkbox 3rem)
->maxHeight('28rem')             // scroll inside the table when it is taller
```

`prefix()`, `suffix()`, `cellPlaceholder()`, `cellWidth()` and `maxHeight()` also take closures.

### Checkbox grids

```php
Matrix::make('permissions')
    ->rows($roles, label: 'name')
    ->columns($permissions, label: 'name')
    ->checkbox()
    ->bulkToggleable()
    ->exclusivePerRow()
```

- `bulkToggleable()` — click a row heading to check or uncheck the whole row (if everything is checked, it unchecks). A column heading does the same for the column; the top-left corner does the whole table. Cells that can't be typed in and combinations that don't exist are not touched.
- `exclusivePerRow()` — at most one checked cell in each row, like radio buttons. Clicking the checked cell again unchecks it. `exclusivePerColumn()` does the same for columns (for example one person on call per day).

### Cells that can't be typed in, and combinations that don't exist

```php
->disabledCells(fn (string $row, string $column): bool => $row === 'admin')
->hiddenCells(fn (string $row, string $column): bool => $row === 'xs' && $column === 'navy')
```

Both get the keys of the row and the column (as strings). You can also ask for `$record`, `$get`, `$operation` and the other things Filament injects.

- `disabledCells()` — the cell is shown with its value, but can't be changed. The server does not accept a change either: whatever the browser sends for that cell, the stored value is kept.
- `hiddenCells()` — the combination does not exist. The cell is drawn as an empty, struck-through box. Its value is never read, never saved and never counted in a total.

Filament's own `disabled()` disables the whole field (values stay visible).

> **Where the "stored value" comes from.** For a locked or missing cell, the matrix puts back the value it reads from the saved record (the JSON attribute or the relationship). On a page that has no record, there is nothing to read, so the matrix falls back to `default()`. If you lock cells on such a page, either read and save through [`->store()`](#a-page-without-a-record-matrixstore) or pass the saved values with `->default(fn () => ...)`. Values you only pass to `$this->form->fill()` are not trusted for locked cells, because they come back from the browser.

## Totals

```php
->totals()                          // row totals on the right, column totals at the bottom, a grand total in the corner
->totals(rows: true, columns: false)
->totalsUsing('average')            // 'sum' (default), 'average', 'count', 'min', 'max'
->totalLabel('Pieces')              // heading of the total row and column
```

Totals update as people type. They are only displayed — they are not part of the saved value.

- In a numeric matrix, sums, averages, minimums and maximums carry the same `prefix()` and `suffix()` as the cells (`$54.48`, `1,030 pcs`). Counts do not.
- `count` is the number of cells that have a value.
- A checkbox matrix always counts the checked cells.
- Text and select matrices can only use `count`; any other summarizer throws an exception.
- Decimals are added without floating-point drift (`0.1 + 0.2` shows `0.30`).
- The default heading is a translated "Total" (and "Average", "Count", "Min", "Max").

## Helping people type

All of this is on by default.

- **Keyboard.** ↑ ↓ move to the cell above or below. Enter moves down, Shift + Enter up. ← → move to the next cell when the cursor is at the edge of the text (in checkbox and select cells, always). Tab works as in any form. Cells that can't be typed in and combinations that don't exist are skipped. Focusing a cell selects what is in it.
- **Paste from Excel or Google Sheets.** Copy a range, put the cursor in a cell and paste: the range fills the table with that cell as its top-left corner. A single piece of text is pasted normally. What does not fit in the table, cells that can't be typed in and combinations that don't exist are left out. Values that are not valid for the cell (letters in a number cell, a choice that doesn't exist) are not entered, and a line under the table says how many were skipped. Checkbox cells read `1`, `true`, `yes`, `x`, `✓` and `○` as checked and `0`, `false`, `no` and empty as unchecked — and yes / no in the 10 interface languages and the TRUE / FALSE of a localized Excel too (`はい` / `いいえ`, `Ja` / `Nein`, `WAHR` / `FALSCH`, `oui` / `non`, `VRAI` / `FAUX`, `sí`, `sì`, `sim` / `não`, `VERDADERO`, `VERO`, `VERDADEIRO` / `FALSO`, `예` / `아니요`, `是` / `否`), in any letter case and also as full-width letters and digits (`ＴＲＵＥ`, `１`). Select cells match the key or the label.
- **Copy the table.** A small *Copy table* button at the top right puts the table, headings included, on the clipboard, ready for a spreadsheet.
- **Fill with one value.** Point at a row or column heading (or focus it) and a small button appears: *Set every cell in "M" to the same value*. Type a value, press Enter, and every cell in that row or column that can be typed in gets it. Pressing Enter on an empty box empties the cells. The top-left corner does the whole table. (Not for checkbox cells — see `bulkToggleable()`.)
- The row and column heading of the cell you are in are highlighted.

Turn any of them off:

```php
->keyboardNavigation(false)
->pasteable(false)
->copyable(false)
->fillable(false)
```

### Unsaved changes: `changeMarks()`

In a large table it is easy to lose track of which cells you have touched. `changeMarks()` marks them until the form is saved:

```php
Matrix::make('stock')
    ->rows(Size::class, label: 'name')
    ->columns(Color::class, label: 'name')
    ->numeric()
    ->changeMarks();
```

- A cell whose value differs from the value it had when the form was opened gets a small triangle in its top-left corner (warning color) — the same mark as Warp Repeater's `warpChangeMarks()`.
- Above the table, *"12 cells changed"*. Click it to move to the changed cells one after another.
- Changing a value back removes its mark. Values are compared as they will be saved, so `23` and `"23"` or an empty cell and `null` are the same.
- The marks stay when saving fails with validation errors (the red borders and the marks show together).
- When the form is saved, the saved values become the new reference and the marks go away. Values you type while the save request is on its way keep their marks.

What counts as a save:

- On the create and edit pages of a Filament resource: only when the record was actually saved (Filament's `RecordSaved` event). A validation error or `$this->halt()` in `beforeSave()` keeps the marks.
- On a page without a record that saves with `saveToStore()`: every call to `saveToStore()`.
- Your own Livewire methods: list them in `resetOn` — a call that ends without validation errors counts.

```php
->changeMarks(resetOn: ['save', 'saveDraft'])
```

If you save another way, for example in a Filament action's closure, tell the field afterwards:

```php
use Qalainau\FilamentWarpMatrix\Forms\Matrix;

Action::make('publish')->action(function (): void {
    // ...save...
    Matrix::markSaved($this);
});
```

## When two people edit the same table

With `relationship()` or `store()`, the matrix remembers what it read when the page was opened and writes only the cells you changed, so a colleague's cells are not put back. If they changed one of your cells to another value, nothing is saved and a message under the field names the cells; what you typed stays on screen. Reload the page to see their values. This works with or without a `statePath()`. A JSON column is saved as a whole, like any Filament field.

With your own `MatrixStore`, `save()` compares with the last `load()` of the same instance. When you load in one request and save in another, keep the array `load()` returned where the browser cannot change it (a `#[Locked]` property) and pass it back: `$store->usingBase($loaded)->save(...)`. Without either, `save()` writes the state as it is.

## Where the values are saved

### A JSON column

The default. The state is saved as it is into the attribute, so the column should be `json` and the model should cast it to `array`.

```php
// migration
$table->json('stock')->nullable();
```

```php
['s' => ['red' => 4, 'blue' => 10], 'm' => ['red' => 7]]
```

Empty cells are not saved, and a row with no values is left out completely.

**Keys that are not in the axes any more are kept.** If you retire the color *Navy*, its numbers stay in the column, so they are there again when the color comes back. Add `pruneUnknownKeys()` to drop them on save instead:

```php
->pruneUnknownKeys()
```

Keys the *browser* sends that are not in the axes are always dropped, whatever you set.

#### Keys with dots, such as `products.view`

Row and column keys may contain dots (`'products.view' => 'View products'`) — permission names usually do. What is saved, what `$form->getState()` returns, what `MatrixStore` reads and writes, and what validation sees all use your keys as they are.

Livewire sends the browser's changes as dotted paths (`data.grants.staff.products.view`), so while the value is on the Livewire component, the field writes `.` as `~d` and `~` as `~t` in the keys. Keys without either character are not changed, so for most grids you never see this. You only meet the written form when you read the field's live state yourself — in `afterStateUpdated()` on a `live()` matrix, or with `$get('grants')` from another field. Turn it back with the field's `decodeState()`:

```php
Matrix::make('grants')
    ->live()
    ->afterStateUpdated(function (Matrix $component, array $state): void {
        $grants = $component->decodeState($state); // ['staff' => ['products.view' => true]]
    })
```

If you put a value into the field with `$set()`, use your keys as they are; the field writes them the Livewire way before the table is drawn. (One limit: a key you `$set()` must not itself contain `~d` or `~t`, as that is read as an escaped `.` or `~`.)

### One row per cell: `relationship()`

When the values should be rows of their own table — to report on them, to join them, to keep a history — save one row per cell. Take a table like this:

```php
Schema::create('stocks', function (Blueprint $table) {
    $table->id();
    $table->foreignId('product_id')->constrained()->cascadeOnDelete();
    $table->foreignId('size_id')->constrained();
    $table->foreignId('color_id')->constrained();
    $table->integer('quantity')->nullable();
    $table->timestamps();

    $table->unique(['product_id', 'size_id', 'color_id']);
});
```

and a `HasMany` (or `MorphMany`) relationship on the model of the form: `Product::stocks()`.

```php
Matrix::make('stocks')
    ->rows(Size::class, label: 'name')
    ->columns(Color::class, label: 'name')
    ->relationship('stocks', row: 'size_id', column: 'color_id', value: 'quantity')
    ->numeric(min: 0)
```

- **`row`, `column`** — the columns of the cell table that hold the key of the row and of the column.
- **`value`** — the column that holds the value. Leave it out for a checkbox matrix to mean *a row exists = checked*.
- **Add a unique index** over the parent, row and column keys, as above. The plugin keeps one row per combination, but only the database can stop two people saving at the same moment from creating two. If two rows for one combination do exist, the first one is updated and the others are deleted on the next save.

How it saves:

- All in one transaction, and **only the cells that changed**. A cell you emptied has its row deleted.
- Rows are created and updated through Eloquent models, so model events, casts and observers run.
- It works in the create form too: the rows are saved after the record.
- Rows for keys that are not in the current axes, and for cells that can't be typed in or don't exist, are never touched.
- The values are not put into the attribute of the record (the field is not dehydrated into the model).

Extra things to set on the rows when they are created (a warehouse, a user):

```php
->mutateCellDataUsing(fn (array $data, string $row, string $column): array => [
    ...$data,
    'warehouse_id' => 3,
])
```

Narrow down which rows of the relationship the matrix reads and writes (for example one warehouse):

```php
->relationship(
    'stocks',
    row: 'size_id',
    column: 'color_id',
    value: 'quantity',
    modifyQueryUsing: fn (Builder $query) => $query->where('warehouse_id', 3),
)
```

If the cell model has a tenant ownership relationship in a panel with tenancy, new rows are tied to the current tenant. The attributes in `$data` are set whatever the `$fillable` of the model says.

### A page without a record: `MatrixStore`

A settings page has no record to hang a relationship on — a table of `role_id` × `permission_id` rows, for example. `MatrixStore` reads and writes that table directly, and `->store()` connects it to the field.

```php
use Qalainau\FilamentWarpMatrix\Forms\Matrix;
use Qalainau\FilamentWarpMatrix\MatrixStore;

public function form(Schema $schema): Schema
{
    return $schema
        ->statePath('data')
        ->components([
            Matrix::make('permissions')
                ->rows(Role::class, label: 'name')
                ->columns(Permission::class, label: 'name')
                ->store(fn (): MatrixStore => MatrixStore::make(RolePermission::class, row: 'role_id', column: 'permission_id'))
                ->checkbox()
                ->bulkToggleable(),
        ]);
}

public function save(): void
{
    $this->form->getState(); // validates

    $result = $this->form->getComponent('permissions')?->saveToStore();

    Notification::make()->title("Saved ({$result->total()} changes)")->success()->send();
}
```

- The field fills itself from the store when the form is filled; you do not pass its value to `fill()`.
- Call `$this->form->getState()` first: it validates. `saveToStore()` does not.
- It writes only what is inside the current axes, and skips cells that can't be typed in or don't exist. A field that is disabled or hidden writes nothing (and `getComponent()` returns `null` for a hidden one, hence the `?->`).
- `saveToStore()` returns a `MatrixSaveResult` with `created`, `updated` and `deleted` (numbers of rows), `hasChanges()` and `total()`.

`MatrixStore::make($source, row: ..., column: ..., value: ...)` takes a model class, a query, or a relationship as `$source`. `value` is left out for *a row exists = checked*. You can also use it by itself:

```php
$store = MatrixStore::make(RolePermission::class, row: 'role_id', column: 'permission_id')
    ->mutateCellDataUsing(fn (array $data, string $row, string $column): array => [...$data, 'granted_by' => auth()->id()])
    ->scopeToTenant(false);              // default true: see Multi-tenancy

$state = $store->load();                 // [row key => [column key => value]]
$result = $store->save($state, rows: $roleIds, columns: $permissionIds);
```

`save()` only touches the rows and columns you pass in, and the model needs a primary key. Like `relationship()`, it saves in one transaction and only the cells that changed.

## Validation

The cell type is checked on the server:

- `numeric()`: it is a number, within `min` and `max`, with no more decimals than allowed.
- `text()`: no longer than `maxLength`.
- `select()`: one of the choices.
- `required()`: every cell that can be typed in is filled. (Cells that can't be typed in and combinations that don't exist are not asked for.)

Add your own rule for every value with `cellRules()`:

```php
->cellRules(['integer', 'multiple_of:6'])

->cellRules(fn (string $row, string $column): array => $column === 'trade' ? ['gte:0', 'lte:500'] : [])
```

**How errors show.** The cells that are wrong get a red border, and the message under the field names the cell: *"M × Red: enter 0 or more."* At most five messages are listed, then *"…and 3 more cells with problems."* When people fix the values and save again, the red borders are gone.

### Rules for row and column totals

Some tables only make sense when a whole row or column adds up: a budget split where every row must come to 100 %, or stock handed out to shops where a column may not go over what is in the warehouse. `cellRules()` looks at one cell at a time, so it cannot check that. Use `rowTotalMust()` and `columnTotalMust()`:

```php
Matrix::make('budget_split')
    ->rows(['marketing' => 'Marketing', 'sales' => 'Sales', 'support' => 'Support'])
    ->columns(['online' => 'Online', 'events' => 'Events', 'print' => 'Print'])
    ->numeric(decimals: 1)
    ->suffix('%')
    ->rowTotalMust(equals: 100);

// a different limit for each column: what the warehouse has of that color
Matrix::make('allocation')
    ->numeric()
    ->columnTotalMust(atMost: fn (string $column): ?int => $warehouse[$column] ?? null);

// between 1 and 10 per row
->rowTotalMust(atLeast: 1, atMost: 10)
```

| Argument | Meaning |
| --- | --- |
| `equals` | The total must be exactly this. Use it alone. |
| `atLeast` | The total must be this or more. |
| `atMost` | The total must be this or less. `atLeast` and `atMost` can be used together. |

Each argument is a number or a closure. The closure receives `$row` (or `$column`) and Filament's usual utilities such as `$get` and `$record`, so the limit can come from another field. Return `null` to leave that row or column without a rule.

**What people see.** The total cell of a row or column that is off turns red as they type, and a list under the table says what to do: *"Total of “Marketing”: make it 100% (now 92%)."* Saving checks the same rules on the server and stops before anything is written. These messages come before the messages about single cells.

Notes:

- Only `numeric()` and `checkbox()` matrices can have total rules. A checkbox total is the number of checked cells. `text()` and `select()` throw an exception.
- A row or column with no values at all is not checked, so a new, empty table is not covered in red. Use `required()` if every cell has to be filled.
- Combinations that don't exist (`hiddenCells()`) are not counted. Cells that can't be typed in (`disabledCells()`) count with their saved value.
- Decimals are compared without floating-point drift: `33.3 + 33.3 + 33.4` is exactly `100`.
- A rule turns on the totals of its axis (the column of row totals for `rowTotalMust()`). Call `->totals(rows: false)` after it to hide them; the rule still works and the list under the table still shows.
- Rules always check the sum. With `totalsUsing('average')` the total cells show averages, so they are not colored; the list under the table still shows.

## Colors while people type: `cellColor()` and `heatmap()`

In a stock or price table, people want to see at a glance where something is off — low stock in red, the expensive prices darker. The read-only [`MatrixEntry`](#showing-a-matrix-matrixentry) has had colors for a while; the input field has the same two methods:

```php
// your own rule: red where fewer than 5 are left
Matrix::make('stock')
    ->numeric()
    ->cellColor(fn (?int $value): ?string => $value !== null && $value < 5 ? 'danger' : null);

// shades by size: the larger the number, the darker (5 steps)
Matrix::make('prices')->numeric(decimals: 2)->heatmap();          // primary
Matrix::make('prices')->numeric(decimals: 2)->heatmap('success');
```

| Method | Arguments | When the color changes |
| --- | --- | --- |
| `cellColor(?Closure $callback)` | The closure receives `$value`, `$row` and `$column` by name, and Filament's utilities such as `$get` and `$record`. Return `'danger'`, `'warning'`, `'success'`, `'info'`, `'primary'`, `'gray'` or `null`. | After the server answers. |
| `heatmap(?string $color = 'primary')` | A Filament color name. | Right away, as people type. |

Notes:

- **`cellColor()` sends the values to the server.** The closure runs on the server, so the field sends what people typed 0.4 seconds after they stop typing, the same as `live(debounce: 400)`, and your `afterStateUpdated()` runs too. A field that is already `live()` keeps its own timing. If you want colors without these requests, use `heatmap()`, or show the values with `MatrixEntry`.
- Because the closure can read other fields with `$get`, a rule like "red below this product's reorder point" works.
- `heatmap()` only colors numbers. Equal values get the middle step. Empty cells, text that is not a number, combinations that don't exist and cells that can't be typed in have no color.
- `cellColor()` and `heatmap()` can't be used together (an exception says so).
- A red border for a wrong value and the change mark of `changeMarks()` stay visible on top of the color.

## Showing a matrix: `MatrixEntry`

The same table, read only, for infolists and view pages:

```php
use Qalainau\FilamentWarpMatrix\Infolists\MatrixEntry;

MatrixEntry::make('stocks')
    ->rows(Size::class, label: 'name')
    ->columns(Color::class, label: 'name')
    ->relationship('stocks', row: 'size_id', column: 'color_id', value: 'quantity')
    ->numeric()
    ->suffix(' pcs')
    ->totals()
    ->cellColor(fn (?int $value) => match (true) {
        $value === null => null,
        $value < 5 => 'danger',
        $value > 500 => 'success',
        default => null,
    })
```

It has the same `layers()`, `layerLabel()`, `rows()`, `columns()`, `rowHeaderLabel()`, the cell types, `prefix()`, `suffix()`, `totals()`, `totalsUsing()`, `totalLabel()`, `hiddenCells()`, `relationship()`, `emptyStateText()` and `maxHeight()` as the field. Totals are calculated on the server. And three of its own:

- `cellColor(Closure)` — `fn (mixed $value, string $row, string $column): ?string`. Return `'danger'`, `'warning'`, `'success'`, `'info'`, `'primary'` or `'gray'` to tint the cell; return `null` for no tint.
- `heatmap(string $color = 'primary')` — shades numeric cells by size, in five steps from the smallest to the largest value. It can't be used together with `cellColor()` (an exception).
- `emptyCellText(string)` — what an empty cell shows (default `—`).

A checkbox matrix shows ✓ for checked cells and nothing for the rest.

## Where you can put it

A matrix works in a resource form, in the form of an action's modal, inside a `Repeater` item, in a `Wizard` step and in tabs.

Two things to know:

1. **A modal of a plain `Action` with `relationship()`** needs the record's values to be put in the form. Filament does not read relationships when it fills a form without arguments (the same is true for `CheckboxList` and friends). `EditAction` does it for you; for an `Action` write it yourself:

   ```php
   Action::make('stock')
       ->fillForm(fn (Product $record) => $record->attributesToArray())
       ->schema([
           Matrix::make('stocks')
               ->rows(Size::class, label: 'name')
               ->columns(Color::class, label: 'name')
               ->relationship('stocks', row: 'size_id', column: 'color_id', value: 'quantity'),
       ])
   ```

2. **`disabledCells()` inside a `Repeater` that has no relationship** (items stored in a JSON column). The value of a cell that can't be typed in is put back from the saved data *by the position of the item*. If someone reorders or deletes items and saves in the same step, a cell can get the value of another item. Avoid `disabledCells()` inside a JSON `Repeater` that can be reordered or deleted from, or use a `Repeater` with `relationship()`.

## Size

A matrix is a plain HTML table, drawn completely. It is meant for up to about **2,000 cells** (for example 40 × 50). The table scrolls sideways inside its box, and the first column and the heading row stay in place; use `maxHeight('30rem')` to scroll vertically as well. There is no virtual scrolling — for a bigger grid, use a Sheet.

It follows dark mode and the colors of your panel (`primary`, `danger`, `gray`). Headings are `<th scope="col|row">`, every input has an `aria-label` such as "M × Red", and cells with a problem have `aria-invalid`.

## Multi-tenancy

Warp Matrix follows [Filament tenancy](https://filamentphp.com/docs/panels/tenancy).

- Axes made from a model class, a query or a relationship only contain the records of the current tenant, when the model has a tenant ownership relationship. `scopeAxesToTenant(false)` turns it off.
- `relationship()` and `MatrixStore` only read and write cell rows of the current tenant, and tie new rows to it, when the cell model has an ownership relationship. `MatrixStore::scopeToTenant(false)` turns it off.
- Only keys that are in the (tenant-scoped) axes are ever written. A key of another tenant's size put into the state by hand is not saved.

## Security

- The browser and the server talk only through the state of the field. Warp Matrix adds **no Livewire methods** that could be called by hand.
- On every request the server cleans what it receives before validating: keys outside the axes are dropped, `hiddenCells()` are dropped, `disabledCells()` are set back to the stored value, numbers sent as text become numbers, and odd shapes (arrays inside a cell) become empty.
- `relationship()` and `MatrixStore` only create, update and delete rows that belong to the form's record (or the tenant) and to keys inside the current axes.
- Labels, groups, descriptions and prefixes are escaped.

## What it does not do

- Two values in one cell (a price *and* a minimum lot), or a different kind of cell in each row or column.
- Add or remove rows and columns on screen. The axes are a master list kept somewhere else; for editing lists of lines, use a `Repeater` or Warp Sheet.
- Select a range, drag to fill, formulas or undo — that is a spreadsheet's job (Warp Sheet).
- Filter, sort or summarize records in a table (Warp Pivot).
- A `BelongsToMany` pivot table as one axis — `CheckboxList` is enough for that.
- Virtual scrolling.

## Requirements

- PHP 8.3+
- Laravel 12 or 13
- Filament 5.8.3 or later
- SQLite, MySQL, MariaDB or PostgreSQL

The interface is in English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese (simplified and traditional).

## Content Security Policy (CSP nonce)

If your app sends a Content Security Policy without `'unsafe-inline'` in `script-src` and gives each response a nonce with Laravel's `Vite::useCspNonce()` (in a middleware, before the page is rendered), the plugin's inline scripts carry that nonce, so nothing is blocked. This is the small script that registers the plugin's Alpine components early on every panel page. Livewire and Filament add the same nonce to their own scripts. Without a nonce, the plugin outputs exactly the same HTML as before.

```php
use Illuminate\Support\Facades\Vite;

// In a middleware, before $next($request):
Vite::useCspNonce();

$response = $next($request);
$response->headers->set(
    'Content-Security-Policy',
    "script-src 'self' 'nonce-".Vite::cspNonce()."' 'unsafe-eval'",
);
```

Keep `'unsafe-eval'`: the Alpine.js bundled with Livewire evaluates `x-data` and `x-on` expressions with `new Function`.

## Troubleshooting

### `php artisan warp:doctor`

If something does not work after installing or updating, run:

```bash
php artisan warp:doctor
```

It checks every Warp plugin in your app at once and changes nothing: the installed versions and whether Filament and Livewire meet each plugin's minimum, whether `php artisan filament:assets` was run after the last update, whether all Warp migrations have run, saved rows that a tenant panel cannot see, and the queue (the `sync` driver, failed Warp jobs). It exits with code 1 when it finds an error, so you can also run it after a deploy. Add `--json` for a machine-readable report. If the Warp tables live on a database connection other than the default one, add `--database=<connection>` to check the migrations and tenant rows there. `php artisan about` also shows a short "Warp" section (versions and assets).

When you contact support, please paste the output.

## Support

Questions before or after buying: [warpui.com/support](https://warpui.com/support?plugin=matrix).

## License

See [LICENSE.md](LICENSE.md).
