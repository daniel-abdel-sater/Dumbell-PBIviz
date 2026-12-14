# Dumbbell Chart — User Documentation

> Covers version **1.3.0.0**. New in this version: [Space between sub-rows and groups](#series), taller sub-rows, and general names for some fields and settings (see [Renamed in 1.3.0.0](#renamed-in-1300)).

## Contents

- [Quick start](#quick-start)
- [Glossary](#glossary)
- [What it does](#what-it-does)
- [Fields](#fields)
  - [Category](#category)
  - [Split by (series)](#split-by-series)
  - [Start](#start)
  - [End](#end)
  - [Estimated End](#estimated-end)
  - [Reference date](#reference-date)
  - [Tooltips](#tooltips)
- [Sample data model](#sample-data-model)
- [Settings](#settings)
  - [Theme](#theme)
  - [Comparison](#comparison)
  - [Rows](#rows)
  - [Series](#series)
  - [Dots and line](#dots-and-line)
  - [Labels](#labels)
  - [Axis](#axis)
  - [Legend](#legend)
  - [Colours](#colours)
  - [Text](#text)
  - [Interaction (format card)](#interaction-format-card)
- [Interaction](#interaction)
- [Common gotchas](#common-gotchas)
- [Tips](#tips)
- [Renamed in 1.3.0.0](#renamed-in-1300)
- [Report files reference (PBIP)](#report-files-reference-pbip)
- [Support](#support)

---

## Quick start

Three steps to a working visual. Everything else is optional and explained below. In Power BI's Visualizations pane the visual is listed as **DanBI Dumbbell**.

1. Drag your **category column** (e.g. Region, Task, Milestone, Product) into the `Category` field.
2. Drag the **"before" value** (e.g. Revenue PY, or a Due date) into `Start`, and the **"after" value** (e.g. Revenue, or a Done date) into `End`.
3. That's it: one row per category, a start dot and an end dot joined by a line, coloured green when it got better, red when it got worse and grey when it stayed within tolerance, with the difference and a summary line.

> Start and End can both be **numbers** (last year vs this year) or both be **dates** (due vs done). For a date column, open its drop-down in the field well and pick **Earliest** or **Latest**, otherwise Power BI counts it.

---

## Glossary

| Term | Meaning |
|---|---|
| **Row** | One category: its name, a start dot, an end dot and the line between them |
| **Start dot** | The "before" value. Hollow ring by default |
| **End dot** | The "after" value, coloured by status. 2 px larger than the start dot |
| **Status** | Good, bad or on target. Numbers: Improved / Flat / Declined. Dates: Early / On time / Late |
| **Series / sub-row** | With a [Split by (series)](#split-by-series) field: one thinner row per value (e.g. 2025, 2026, Target) under each category. The sub-rows of one category form a **group** |
| **Comparison series** | The series the other sub-rows are judged against, e.g. Target |
| **Tolerance** | How much change still counts as on target: ± a percentage for numbers, ± days (or business days, or weeks) for dates |
| **Difference label** | The text after the right-most dot, e.g. `+8.3%` or `18 days late` |
| **Estimate** | An Estimated End value used when End is blank. Drawn as a dashed hollow end dot and a dashed line, tagged `(est.)` |
| **Today line** | A vertical line on date charts at the Reference date, or at today's date |
| **Summary line** | One line under the rows counting the statuses, e.g. `5 of 8 improved · 2 declined · 1 flat (±2%)` |

---

## What it does

- Draws one row per category with a start dot and an end dot joined by a line: before vs after, due vs done, last year vs this year
- Colours each row good, bad or on target from the direction you choose ("Better when End is Higher / Lower / Earlier / Later") and an on-target tolerance
- Works with numbers (difference as % or absolute, in the End measure's format) and with dates (difference in calendar days, business days or weeks, plus a Today line)
- Optionally splits each category into sub-rows, e.g. by year, scenario or channel, and judges each one against a comparison series: good, warning or bad
- Fills a missing End with an Estimated End, drawn dashed and tagged `(est.)`
- Sorts by data order, worst difference first, start value, end value or name, and counts every status in a summary line
- Cross-filters other visuals, is highlighted by them, and supports tooltips, the right-click menu, keyboard, bookmarks and high contrast

---

## Fields

Bind these in the Visualizations pane. **Category, Start and End are required**; the rest is optional.

### Category

- **What it is**: one row per value — region, task, milestone, product
- **Required**: ✅
- **How to use**: drag a column, e.g. `Sales[Region]` or `Projects[Milestone]`
- **Special treatment**: up to 1,000 categories are loaded. Past that, the summary line adds `showing first 1000`. Blank names show as `(Blank)`

### Split by (series)

- **What it is**: one sub-row per value under each category, e.g. year, scenario or channel for each region
- **Required**: ⚪ — leave it empty for one row per category
- **How to use**: drag a column, e.g. `Sales[Channel]`. Start and End are then worked out for each category and series. When the series is a small helper table, the measures switch on its value, as below
- **Order**: the sub-rows follow the column's own sort order. To change it, set the column's **Sort by column** in the model
- **Blank values**: a sub-row with no Start or no End (and no Estimated End) shows `no value`, or is hidden ([Series](#series) → Blank series). A category with no values in any series is hidden and counted in the summary line
- **Special treatment**: up to 12 series are drawn. Past that, the summary line adds `showing first 12 series`. The status colours only the end dot and the difference label; the line and the start dot keep the series' own look
- **DAX example**:
  ```dax
  Scenario Start =
  SWITCH ( SELECTEDVALUE ( Scenario[Name] ),
      "Target", [Target start],
      "Best",   [Best case start],
      "Worst",  [Worst case start]
  )
  ```

### Start

- **What it is**: the "before" value (prior year, due date, opening balance). Drawn as the start dot
- **Required**: ✅
- **How to use**: a numeric measure, or a date. For a date column, set the well drop-down to **Earliest** or **Latest**
- **Special treatment**: the visual reads the type of Start to decide whether the chart is a number chart or a date chart, and shows only the matching settings in [Comparison](#comparison) and [Axis](#axis)
- **DAX example**:
  ```dax
  Revenue PY = CALCULATE([Revenue], SAMEPERIODLASTYEAR('Date'[Date]))
  ```

### End

- **What it is**: the "after" value (this year, done date, closing balance). Drawn as the end dot, coloured by status
- **Required**: ✅
- **How to use**: same type as Start — both numbers or both dates. A mix shows *Start and End must both be numbers or both be dates.*
- **Special treatment**: End's format string is used for the value labels, axis ticks and the Absolute difference. A row with a blank Start or End is hidden and counted in the summary line, e.g. `1 row hidden (missing dates)`
- **DAX example**:
  ```dax
  Revenue = SUM(Sales[Amount])
  ```

### Estimated End

- **What it is**: used in place of End when End is blank, e.g. an expected date for an item that isn't done yet
- **Required**: ⚪
- **How to use**: bind a measure of the same type as End, e.g. `Projects[Expected date]` set to Latest
- **Special treatment**: estimated rows get a dashed line, a hollow dashed end dot ([Dots and line](#dots-and-line) → Estimated end dot) and an `(est.)` tag on the difference ([Labels](#labels) → (est.) tag). The legend adds an **Estimate** entry and the tooltip says `(estimate)`

### Reference date

- **What it is**: the date of the Today line on a date chart
- **Required**: ⚪ — when blank, the line sits at today's date
- **How to use**: bind a date measure, e.g. a status date. Turn the line off in [Axis](#axis) → Today line
- **DAX example**:
  ```dax
  Status date = MAX(Projects[Status date])
  ```

### Tooltips

- **What it is**: extra lines in the hover tooltip
- **Required**: ⚪
- **How to use**: drag any measures. Each one is added under Start, End, Difference and Status, in its own format. Report-page tooltips are supported

---

## Sample data model

The examples use two small tables. Any model with a category and two values of the same type works.

```
┌──────────────────────┐        ┌──────────────────────────┐
│ Sales                │        │ Projects                 │
├──────────────────────┤        ├──────────────────────────┤
│ Region               │        │ Milestone                │
│ Date  ──► 'Date'     │        │ Due date                 │
│ Amount               │        │ Done date     (blank if  │
└──────────────────────┘        │                not done) │
                                │ Expected date            │
                                │ Status date              │
                                └──────────────────────────┘
```

| Chart | Category | Start | End | Estimated End |
|---|---|---|---|---|
| Revenue, last year vs this year | `Sales[Region]` | `[Revenue PY]` | `[Revenue]` | — |
| Milestones, due vs done | `Projects[Milestone]` | `Due date` (Earliest) | `Done date` (Latest) | `Expected date` (Latest) |

---

## Settings

> **Five settings you'll touch most**
> 1. [Comparison](#comparison) → **Better when End is** — Higher / Lower for numbers, Earlier / Later for dates
> 2. [Comparison](#comparison) → **On-target tolerance** — how much change still counts as on target
> 3. [Rows](#rows) → **Sort by** — Difference (worst first) puts the problems on top
> 4. [Colours](#colours) → **Preset** — Blue / orange is colour-blind safe
> 5. [Theme](#theme) → **Mode** — Transparent, Dark or Light

Settings appear once the three required fields are bound. Number-only and date-only settings are shown only for the matching chart.

### Theme

| Setting | Default | What it does |
|---|---|---|
| Mode | Transparent | Transparent (no background, sits on the report canvas), Dark or Light. Light uses darker versions of the colour presets for contrast |

### Comparison

| Setting | Default | What it does |
|---|---|---|
| Better when End is (numbers) | Higher | Higher: an increase is good. Lower: a decrease is good (costs, defects) |
| Better when End is (dates) | Earlier | Earlier: an End before Start is good. Later: a later End is good |
| On-target tolerance (%) (numbers) | 2 | Rows within ± this % change are on target |
| On-target tolerance (dates) | 3 | In the date unit below |
| Difference label (numbers) | Percent | Percent (`+8.3%`) or Absolute (`+$1.4M`, in End's format) |
| Difference label style (dates) | Words | Words (`18 days late`) or Signed (`+18 d`, `−7 d`). Signed reads better for a lag or a duration. Always End minus Start. Units: `d`, `bd` (business days), `wks` |
| Date unit (dates) | Calendar days | Calendar days, Business days (Monday to Friday) or Weeks |

With a [Split by (series)](#split-by-series) field, these are added:

| Setting | Default | What it does |
|---|---|---|
| Compare against series | None | None: every sub-row is judged on its own, as above. First series: the others are judged against the first one. By name: type the name in **Comparison series name** |
| Comparison series name | — | Shown for By name, e.g. `Target`. Upper and lower case don't matter. A name that doesn't exist is reported in the summary line |
| Minimum difference | 0 | A sub-row whose difference is at or below this is **bad**. Dates: in the date unit. Numbers: in End's unit |
| Warning tolerance | 0 | A sub-row whose difference is below the comparison series' by more than this is a **warning** |

With a comparison series, each other sub-row is judged in this order (the On-target tolerance no longer applies):

1. Difference at or below the minimum difference → **bad**
2. Difference below the comparison series', by more than the warning tolerance → **warning**. Skipped for a category without a comparison value
3. Otherwise → **good**

The comparison series itself has no status and keeps its series colour. *Better when End is* sets the sign: with Later or Higher, a bigger End minus Start is better; with Earlier or Lower, the rules use Start minus End. Numbers are compared on the difference itself, not on %.

Numbers are always judged on the % change, whichever label you show. A Start of 0 has no %: the label shows `n/a` and the row is judged on the direction of the change.

### Rows

| Setting | Default | What it does |
|---|---|---|
| Sort by | Data order | Data order, Difference (worst first), Start value, End value or Category A–Z |
| Row height | Auto | Auto fits the rows to the visual's height (28–120 px each). Fixed shows **Height (px)** (default 92, 28–160) |
| Name width | Auto | Auto sizes to the longest name (up to 40 % of the width). Fixed shows **Width (px)** (default 280, 80–600) |
| Alternate row background | Off | Faint banding on every other row |

When the rows don't fit, the row area scrolls; the axis, legend and summary stay put.

With a [Split by (series)](#split-by-series) field, sorting moves whole categories and the sub-rows keep their order: Difference puts bad first, then warning, then good, and the smallest difference first within each. Start value uses the earliest Start in the category, End value the latest End. Row height is set in [Series](#series), and the banding alternates per category.

### Series

Shown with a [Split by (series)](#split-by-series) field. **Layout** holds the settings for all series:

| Setting | Default | What it does |
|---|---|---|
| Sub-row height | Auto | Auto fits the sub-rows to the visual's height (14–40 px each). Fixed shows **Height (px)** (default 28, 14–200): raise it to make every group taller. Dots and labels shrink to fit low sub-rows |
| Space between sub-rows (px) | 0 | 0–100. Empty space between the series inside one category |
| Space between groups (px) | 10 | 0–200. Empty space between categories, with a thin divider in the middle |
| Series label width | Auto | Auto sizes to the longest series name (up to 25 % of the width). Fixed shows **Width (px)** (default 80, 30–300) |
| Name position | Centre | Category name centred on its sub-rows, or level with the first one (Top) |
| Blank series | Show text | Show text, or Hide the sub-row |
| Blank text | no value | The text for a sub-row without a Start or an End |
| Blank text colour | Follows the theme | Colour of that text |

To open up a crowded chart, set **Space between sub-rows** and **Space between groups** first, then Sub-row height to Fixed if the sub-rows themselves should be taller. On Auto, added space shrinks the sub-rows to 28 px at most; when they still don't fit, the rows scroll.

Then one section per series, named after its value:

| Setting | Default | What it does |
|---|---|---|
| Line style | Solid (2nd series: Dashed) | Solid or Dashed |
| Line colour | By position | 1st `#A4C8E1`, 2nd `#66788A`, 3rd `#3A4A5C`, then the report theme's colours. Also colours the start dot, and the end dot of the comparison series |
| Line width (px) | 1st: 3, others: [Dots and line](#dots-and-line) | 1–18 |
| Start dot | Hollow | Hollow ring or Filled |
| Show series label | On | The series name next to its sub-row |

On a dark page, pick lighter line colours for the 2nd and 3rd series, or raise [Dots and line](#dots-and-line) → Line opacity.

### Dots and line

| Setting | Default | What it does |
|---|---|---|
| Dot size (px) | 14 | 6–28. The end dot is 2 px larger |
| Line width (px) | 6 | 2–18 |
| Line opacity (%) | 55 | 10–100 |
| Start dot | Hollow | Hollow ring or Filled |
| Estimated end dot | Hollow dashed | Hollow dashed, or Filled, dashed line |

When Start and End are equal, the row shows a single ring.

### Labels

| Setting | Default | What it does |
|---|---|---|
| Values at dots | Off | The start and end values above the dots. The start value gives way when the two would overlap. With series, shown when the sub-rows are high enough (about 34 px) |
| Difference | On | The difference label after the right-most dot (before the left-most one when it doesn't fit), in the status colour unless you set one in [Text](#text) |
| (est.) tag | On | Adds `(est.)` to the difference of estimated rows |
| Summary line | On | The status counts under the rows |

### Axis

| Setting | Default | What it does |
|---|---|---|
| Position | Bottom | Bottom or Top |
| Gridlines | On | Dashed lines at each tick. Numbers: the 0 line is solid |
| Gridline colour | Follows the theme | Also colours the dividers between categories when a series is bound |
| Start at zero (numbers) | Off | Extends the scale to 0 |
| Date ticks (dates) | Auto | Auto (up to 10 weeks: weekly, up to 18 months: monthly, else quarterly), Week, Month or Quarter |
| Today line (dates) | On | Uses the [Reference date](#reference-date) measure, or today's date when it is blank |
| Today label (dates) | Today | Text of the line's label, shown with its date, e.g. `Today · 8 Dec` |
| Today colour (dates) | Follows the theme | The Today line, its label and its legend mark |

### Legend

| Setting | Default | What it does |
|---|---|---|
| Show | On | The start dot, End · good, End · bad, Estimate (when a row uses the Estimated End) and the Today line, named after your measures, e.g. `Revenue · higher`. With series: a line sample per series, then the statuses, e.g. `On track`, `Below Target`, `Difference ≤ 0 days` |
| Position | Top right | Top left, Top right, Bottom left or Bottom right |

### Colours

| Setting | Default | What it does |
|---|---|---|
| Preset | Green / red | Green / red, Blue / orange (colour-blind safe), Accent / grey or Custom |
| Good, Bad, On target, Start dot | — | Colour pickers, shown when Preset is Custom |
| Warning | — | Colour picker, shown when Preset is Custom and a comparison series is set |

### Text

Each text has its own size and colour. A colour you haven't set follows the [Theme](#theme) mode; once set, it stays the same in every mode. *Reset to default* makes it follow the mode again. Windows high contrast always uses its own colours.

| Text | Size (default, range) | Colour |
|---|---|---|
| Legend | 15, 10–28 | Legend colour |
| Row names (Y axis) | 17, 11–32 | Row names (Y axis) colour |
| Series labels (with series) | 13, 9–24 | Series labels colour |
| Axis labels (X axis) | 14, 9–24 | Axis labels (X axis) colour |
| Value labels | 13, 9–24 | Start value colour and End value colour |
| Difference labels | 16, 10–32 | By status (default), or Custom: one colour for all |
| Summary | 15, 10–28 | Summary colour |

The Today label's colour is in [Axis](#axis), and the blank series text's colour is in [Series](#series).

### Interaction (format card)

| Setting | Default | What it does |
|---|---|---|
| Dim others (%) | 30 | 10–60. Opacity of rows that are not selected or highlighted |

---

## Interaction

- **Hover a row** — tooltip with Start, End (`(estimate)` when it is), Difference, Status and your [Tooltips](#tooltips) fields
- **Click a row** — filters or highlights other visuals by that category; the other rows dim. Ctrl+click adds rows; click the same row or empty space to clear
- **With series** — click a sub-row to select that category and series; click the category name to select the whole category. The tooltip adds the series, and the comparison series' difference when one is set
- **Right-click** — Power BI's menu: Drill through, Include, Exclude, Copy
- **Other visuals** — filter this one, or highlight it: rows without highlighted data dim
- **Keyboard** — Tab into the rows, ↑ ↓ between rows, Enter or Space to select, Esc to clear, Shift+F10 for the menu. With series, Home and End jump to the first and last category
- **Data changes** — rows slide to their new position and the dots move to their new values (skipped when Windows' reduce-motion is on, or above 100 rows)

---

## Common gotchas

- **"My date column shows as numbers or a mismatch message"** → Power BI put it in the well as **Count**. Open its drop-down and pick **Earliest** or **Latest**.
- **"Start and End must both be numbers or both be dates"** → one well holds a number and the other a date. Use two measures of the same type.
- **"Some rows are missing"** → a row needs both Start and End (or an Estimated End). The summary line counts them: `1 row hidden (missing values)`.
- **"A row is grey although it changed"** → it is inside the [On-target tolerance](#comparison). Lower the tolerance to 0 to colour every change.
- **"Everything is red after a good year"** → check [Better when End is](#comparison): Lower suits costs and defects, Higher suits revenue.
- **"Names and labels disappeared"** → below 280 px wide the visual shows the dots only. Names stay in the tooltip. Series labels already go below 340 px.
- **"The sub-rows are in the wrong order"** → they follow the series column. Set its **Sort by column** in the model, e.g. `Type` sorted by `Order`.
- **"The statuses changed when I filtered the series"** → with Compare against series set to First series, hiding the first one makes the next one the comparison series. Use By name. Without the comparison series in the data, only the minimum difference is checked, and the summary line says so.
- **"A difference of exactly 0 shows red"** → with a comparison series, a difference equal to the minimum difference is bad. Set [Minimum difference](#comparison) to −1 to accept a difference of 0.
- **"A scrollbar appeared"** → the rows can't fit at 28 px each, or Row height is Fixed, or with series the sub-rows and the space you added are taller than the visual. Lower them, filter the categories or make the visual taller.

---

## Tips

- **Scenarios side by side** — Category = Region, Split by = a small table with your scenario names, e.g. `Target`, `Best`, `Worst` (sorted by an order column), Start and End = measures that switch on the scenario. Comparison: Compare against series First series. Rows: Sort by Difference (worst first). Each scenario then shows bad at a difference of 0 or less, a warning when it is below Target, and good otherwise
- **Gap between two dates** — Start = first date, End = second date, Better when End is Later, Difference label style Signed: a gap of 0 days or less shows as bad once a comparison series is set
- **Projects look** — Start = Due date, End = Done date, Estimated End = Expected date, Sort by Difference (worst first), Date unit Business days
- **Year-on-year look** — Start = Revenue PY, End = Revenue, Difference label Percent, Values at dots on
- **Costs** — Better when End is Lower, so savings show green
- **Colour-blind readers** — Colours → Preset Blue / orange
- **High contrast** — Windows high-contrast themes are applied automatically; the selected row gets an outline instead of dimming the others
- **Bookmarks** — keep and restore the selection

---

## Renamed in 1.3.0.0

Only the names you see changed. Saved reports keep their fields and settings, because the [internal names](#report-files-reference-pbip) are the same as before.

| Before | Now |
|---|---|
| End forecast | Estimated End |
| Baseline series name | Comparison series name |
| Below-baseline tolerance | Warning tolerance |
| Forecast end dot | Estimated end dot |
| (fcst) tag | (est.) tag |
| Group gap (px) | Space between groups (px) |
| Legend: Forecast | Estimate |
| Tooltip: (forecast), Baseline | (estimate), Comparison series |
| Blank text default: not started | no value |

---

## Report files reference (PBIP)

For writing the visual straight into a Power BI project (`.pbip`, PBIR format), by script or with an AI assistant. Not needed when you build the report in Power BI Desktop.

- **Visual type (GUID)**: `danbiDumbbellC6832D22`
- Close Power BI Desktop before editing the files, and reopen the project afterwards.

### Adding the visual to a project

The simplest way is to import the `.pbiviz` once in Power BI Desktop (Visualizations pane → **…** → Import a visual from a file) and save. By hand:

1. A `.pbiviz` is a zip file. Extract it to `<Report>.Report/CustomVisuals/danbiDumbbellC6832D22/`, so that folder holds `package.json` and `resources/danbiDumbbellC6832D22.pbiviz.json`.
2. Add this entry to `resourcePackages` in `<Report>.Report/definition/report.json`:

```json
{
  "name": "danbiDumbbellC6832D22",
  "type": "CustomVisual",
  "items": [
    {
      "name": "danbiDumbbellC6832D22.pbiviz.json",
      "path": "danbiDumbbellC6832D22.pbiviz.json",
      "type": "CustomVisualMetadata"
    }
  ]
}
```

### Field names

Keys of `visual.query.queryState`:

| Internal name | Field | Takes | Max | Required |
|---|---|---|---|---|
| `category` | Category | A column, never a measure | 1 | ✅ |
| `series` | Split by (series) | A column, never a measure | 1 | ⚪ |
| `start` | Start | A measure or an aggregated column | 1 | ✅ |
| `end` | End | A measure or an aggregated column | 1 | ✅ |
| `endForecast` | Estimated End | A measure or an aggregated column | 1 | ⚪ |
| `reference` | Reference date | A measure or an aggregated column | 1 | ⚪ |
| `tooltips` | Tooltips | Measures or aggregated columns | — | ⚪ |

A date column must be aggregated: `"Function": 3` is Earliest, `"Function": 4` is Latest.

### Setting names

Keys of `visual.objects`, as `card.property`. Leave a setting out to keep its default. Text values are case-sensitive.

| Internal name | Setting | Values | Default |
|---|---|---|---|
| `theme.mode` | Mode | `transparent`, `dark`, `light` | `transparent` |
| `comparison.betterWhenNumber` | Better when End is (numbers) | `higher`, `lower` | `higher` |
| `comparison.betterWhenDate` | Better when End is (dates) | `earlier`, `later` | `earlier` |
| `comparison.toleranceNumber` | On-target tolerance (%) | 0–1000 | 2 |
| `comparison.toleranceDate` | On-target tolerance (dates) | 0–1000, in the date unit | 3 |
| `comparison.diffLabel` | Difference label (numbers) | `percent`, `absolute` | `percent` |
| `comparison.diffStyle` | Difference label style (dates) | `words`, `signed` | `words` |
| `comparison.dateUnit` | Date unit | `days`, `business`, `weeks` | `days` |
| `comparison.compareTo` | Compare against series | `none`, `first`, `name` | `none` |
| `comparison.baselineName` | Comparison series name, when `compareTo` is `name` | Any text | empty |
| `comparison.minDiff` | Minimum difference | Any number, in the date unit or End's unit | 0 |
| `comparison.baselineTolerance` | Warning tolerance | 0 or more, in the same unit | 0 |
| `rows.sortBy` | Sort by | `data`, `diff`, `start`, `end`, `category` | `data` |
| `rows.heightMode` | Row height | `auto`, `fixed` | `auto` |
| `rows.height` | Height (px), when fixed | 28–160 | 92 |
| `rows.nameWidthMode` | Name width | `auto`, `fixed` | `auto` |
| `rows.nameWidth` | Width (px), when fixed | 80–600 | 280 |
| `rows.zebra` | Alternate row background | true / false | false |
| `series.heightMode` | Sub-row height | `auto`, `fixed` | `auto` |
| `series.height` | Height (px), when fixed | 14–200 | 28 |
| `series.rowGap` | Space between sub-rows (px) | 0–100 | 0 |
| `series.gap` | Space between groups (px) | 0–200 | 10 |
| `series.labelWidthMode` | Series label width | `auto`, `fixed` | `auto` |
| `series.labelWidth` | Width (px), when fixed | 30–300 | 80 |
| `series.namePosition` | Name position | `centre`, `top` | `centre` |
| `series.blankMode` | Blank series | `text`, `hide` | `text` |
| `series.blankText` | Blank text | Any text | `no value` |
| `series.blankColor` | Blank text colour | Colour | theme mode |
| `series.lineStyle` | Line style, per series | `solid`, `dashed` | 2nd series `dashed`, others `solid` |
| `series.lineColor` | Line colour, per series | Colour | `#A4C8E1`, `#66788A`, `#3A4A5C`, then theme colours |
| `series.lineWidth` | Line width (px), per series | 1–18 | 1st series 3, others `shapes.lineWidth` |
| `series.startStyle` | Start dot, per series | `hollow`, `filled` | `hollow` |
| `series.showLabel` | Show series label, per series | true / false | true |
| `shapes.dotSize` | Dot size (px) | 6–28 | 14 |
| `shapes.lineWidth` | Line width (px) | 2–18 | 6 |
| `shapes.lineOpacity` | Line opacity (%) | 10–100 | 55 |
| `shapes.startStyle` | Start dot | `hollow`, `filled` | `hollow` |
| `shapes.forecastStyle` | Estimated end dot | `hollowDashed`, `filledDashed` | `hollowDashed` |
| `labels.showValues` | Values at dots | true / false | false |
| `labels.showDiff` | Difference | true / false | true |
| `labels.showForecastTag` | (est.) tag | true / false | true |
| `labels.showSummary` | Summary line | true / false | true |
| `axis.position` | Position | `bottom`, `top` | `bottom` |
| `axis.gridlines` | Gridlines | true / false | true |
| `axis.gridlineColor` | Gridline colour | Colour | theme mode |
| `axis.startAtZero` | Start at zero (numbers) | true / false | false |
| `axis.dateTicks` | Date ticks | `auto`, `week`, `month`, `quarter` | `auto` |
| `axis.showReference` | Today line | true / false | true |
| `axis.referenceLabel` | Today label | Any text | `Today` |
| `axis.referenceColor` | Today colour | Colour | theme mode |
| `legend.show` | Show | true / false | true |
| `legend.position` | Position | `TopLeft`, `TopRight`, `BottomLeft`, `BottomRight` | `TopRight` |
| `colors.preset` | Preset | `greenRed`, `blueOrange`, `accentGrey`, `custom` | `greenRed` |
| `colors.good` | Good, when Preset is custom | Colour | `#34d399` |
| `colors.bad` | Bad, when Preset is custom | Colour | `#f87171` |
| `colors.onTarget` | On target, when Preset is custom | Colour | `#a3adbd` |
| `colors.start` | Start dot, when Preset is custom | Colour | `#8b97aa` |
| `colors.warning` | Warning, when Preset is custom | Colour | `#fbbf24` |
| `text.legendColor` | Legend colour | Colour | theme mode |
| `text.namesColor` | Row names (Y axis) colour | Colour | theme mode |
| `text.seriesColor` | Series labels colour | Colour | theme mode |
| `text.axisColor` | Axis labels (X axis) colour | Colour | theme mode |
| `text.startValueColor` | Start value colour | Colour | theme mode |
| `text.endValueColor` | End value colour | Colour | theme mode |
| `text.summaryColor` | Summary colour | Colour | theme mode |
| `text.diffColorBy` | Difference labels colour | `status`, `custom` | `status` |
| `text.diffColor` | Custom colour, when `diffColorBy` is `custom` | Colour | theme mode |
| `text.legendSize` | Legend size | 10–28 | 15 |
| `text.namesSize` | Row names (Y axis) size | 11–32 | 17 |
| `text.seriesSize` | Series labels size | 9–24 | 13 |
| `text.valuesSize` | Value labels size | 9–24 | 13 |
| `text.diffSize` | Difference labels size | 10–32 | 16 |
| `text.axisSize` | Axis labels (X axis) size | 9–24 | 14 |
| `text.summarySize` | Summary size | 10–28 | 15 |
| `interaction.dimOpacity` | Dim others (%) | 10–60 | 30 |

How each kind of value is written:

| Kind | JSON |
|---|---|
| Text or choice | `{ "expr": { "Literal": { "Value": "'diff'" } } }` (single quotes inside the string) |
| Number | `{ "expr": { "Literal": { "Value": "5D" } } }` |
| True / false | `{ "expr": { "Literal": { "Value": "true" } } }` |
| Colour | `{ "solid": { "color": { "expr": { "Literal": { "Value": "'#34d399'" } } } } }` |

### Settings per series

`series.lineStyle`, `lineColor`, `lineWidth`, `startStyle` and `showLabel` are saved once per series. Each series is its own entry in the `series` array, with a `selector` that names the column and the value. The settings for all series go in an entry without a selector:

```json
"series": [
  {
    "properties": {
      "gap": { "expr": { "Literal": { "Value": "12D" } } }
    }
  },
  {
    "properties": {
      "lineColor": { "solid": { "color": { "expr": { "Literal": { "Value": "'#A4C8E1'" } } } } },
      "lineWidth": { "expr": { "Literal": { "Value": "3D" } } }
    },
    "selector": {
      "data": [{
        "scopeId": {
          "Comparison": {
            "ComparisonKind": 0,
            "Left": { "Column": { "Expression": { "SourceRef": { "Entity": "Scenario" } }, "Property": "Name" } },
            "Right": { "Literal": { "Value": "'Target'" } }
          }
        }
      }]
    }
  }
]
```

The column in the selector must be the one bound to `series`. A per-series setting without a selector has no effect.

### Example

The `visual` part of a `visual.json`: milestones, due vs done with an estimate, worst first, 5 business days of tolerance. Here `Done on` and `Expected on` are measures, and `Due date` is a column set to Earliest.

```json
"visual": {
  "visualType": "danbiDumbbellC6832D22",
  "query": {
    "queryState": {
      "category": {
        "projections": [{
          "field": { "Column": { "Expression": { "SourceRef": { "Entity": "Projects" } }, "Property": "Milestone" } },
          "queryRef": "Projects.Milestone",
          "nativeQueryRef": "Milestone",
          "active": true
        }]
      },
      "start": {
        "projections": [{
          "field": {
            "Aggregation": {
              "Expression": { "Column": { "Expression": { "SourceRef": { "Entity": "Projects" } }, "Property": "Due date" } },
              "Function": 3
            }
          },
          "queryRef": "Min(Projects.Due date)",
          "nativeQueryRef": "Earliest Due date",
          "displayName": "Due"
        }]
      },
      "end": {
        "projections": [{
          "field": { "Measure": { "Expression": { "SourceRef": { "Entity": "Projects" } }, "Property": "Done on" } },
          "queryRef": "Projects.Done on",
          "nativeQueryRef": "Done on",
          "displayName": "Done"
        }]
      },
      "endForecast": {
        "projections": [{
          "field": { "Measure": { "Expression": { "SourceRef": { "Entity": "Projects" } }, "Property": "Expected on" } },
          "queryRef": "Projects.Expected on",
          "nativeQueryRef": "Expected on",
          "displayName": "Expected"
        }]
      }
    }
  },
  "objects": {
    "comparison": [{
      "properties": {
        "toleranceDate": { "expr": { "Literal": { "Value": "5D" } } },
        "dateUnit": { "expr": { "Literal": { "Value": "'business'" } } }
      }
    }],
    "rows": [{
      "properties": {
        "sortBy": { "expr": { "Literal": { "Value": "'diff'" } } }
      }
    }]
  },
  "drillFilterOtherVisuals": true
}
```

---

## Support

- **Email**: [support@danbistudio.com](mailto:support@danbistudio.com)
- **Website**: [danbistudio.com](https://danbistudio.com)
- **Response time**: within 2 business days

> Dumbbell Chart is free: every feature is included.
