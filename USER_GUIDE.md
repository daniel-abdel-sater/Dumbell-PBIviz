# Dumbbell Chart — User Documentation

## Contents

- [Quick start](#quick-start)
- [Glossary](#glossary)
- [What it does](#what-it-does)
- [Fields](#fields)
  - [Category](#category)
  - [Start](#start)
  - [End](#end)
  - [End forecast](#end-forecast)
  - [Reference date](#reference-date)
  - [Tooltips](#tooltips)
- [Sample data model](#sample-data-model)
- [Settings](#settings)
  - [Theme](#theme)
  - [Comparison](#comparison)
  - [Rows](#rows)
  - [Dots and line](#dots-and-line)
  - [Labels](#labels)
  - [Axis](#axis)
  - [Legend](#legend)
  - [Colours](#colours)
  - [Text sizes](#text-sizes)
  - [Interaction (format card)](#interaction-format-card)
- [Interaction](#interaction)
- [Common gotchas](#common-gotchas)
- [Tips](#tips)
- [Report files reference (PBIP)](#report-files-reference-pbip)
- [Support](#support)

---

## Quick start

Three steps to a working visual. Everything else is optional and explained below. In Power BI's Visualizations pane the visual is listed as **DanBI Dumbbell**.

1. Drag your **category column** (e.g. Region, Task, Milestone, Product) into the `Category` field.
2. Drag the **"before" value** (e.g. Revenue PY, or a Plan date) into `Start`, and the **"after" value** (e.g. Revenue, or an Actual date) into `End`.
3. That's it: one row per category, a start dot and an end dot joined by a line, coloured green when it got better, red when it got worse and grey when it stayed within tolerance, with the difference and a summary line.

> Start and End can both be **numbers** (last year vs this year) or both be **dates** (plan vs actual). For a date column, open its drop-down in the field well and pick **Earliest** or **Latest**, otherwise Power BI counts it.

---

## Glossary

| Term | Meaning |
|---|---|
| **Row** | One category: its name, a start dot, an end dot and the line between them |
| **Start dot** | The "before" value. Hollow ring by default |
| **End dot** | The "after" value, coloured by status. 2 px larger than the start dot |
| **Status** | Good, bad or on target. Numbers: Improved / Flat / Declined. Dates: Early / On time / Late |
| **Tolerance** | How much change still counts as on target: ± a percentage for numbers, ± days (or business days, or weeks) for dates |
| **Difference label** | The text after the right-most dot, e.g. `+8.3%` or `18 days late` |
| **Forecast** | An End forecast value used when End is blank. Drawn as a dashed hollow end dot and a dashed line, tagged `(fcst)` |
| **Today line** | A vertical line on date charts at the Reference date, or at today's date |
| **Summary line** | One line under the rows counting the statuses, e.g. `5 of 8 improved · 2 declined · 1 flat (±2%)` |

---

## What it does

- Draws one row per category with a start dot and an end dot joined by a line: before vs after, plan vs actual, last year vs this year
- Colours each row good, bad or on target from the direction you choose ("Better when End is Higher / Lower / Earlier / Later") and an on-target tolerance
- Works with numbers (difference as % or absolute, in the End measure's format) and with dates (difference in calendar days, business days or weeks, plus a Today line)
- Fills a missing End with an End forecast, drawn dashed and tagged `(fcst)`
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

### Start

- **What it is**: the "before" value (prior year, plan, baseline). Drawn as the start dot
- **Required**: ✅
- **How to use**: a numeric measure, or a date. For a date column, set the well drop-down to **Earliest** or **Latest**
- **Special treatment**: the visual reads the type of Start to decide whether the chart is a number chart or a date chart, and shows only the matching settings in [Comparison](#comparison) and [Axis](#axis)
- **DAX example**:
  ```dax
  Revenue PY = CALCULATE([Revenue], SAMEPERIODLASTYEAR('Date'[Date]))
  ```

### End

- **What it is**: the "after" value (this year, actual). Drawn as the end dot, coloured by status
- **Required**: ✅
- **How to use**: same type as Start — both numbers or both dates. A mix shows *Start and End must both be numbers or both be dates.*
- **Special treatment**: End's format string is used for the value labels, axis ticks and the Absolute difference. A row with a blank Start or End is hidden and counted in the summary line, e.g. `1 row hidden (missing dates)`
- **DAX example**:
  ```dax
  Revenue = SUM(Sales[Amount])
  ```

### End forecast

- **What it is**: used in place of End when End is blank, e.g. a forecast finish date for a milestone that hasn't finished
- **Required**: ⚪
- **How to use**: bind a measure of the same type as End, e.g. `Projects[Forecast date]` set to Latest
- **Special treatment**: forecast rows get a dashed line, a hollow dashed end dot ([Dots and line](#dots-and-line) → Forecast end dot) and a `(fcst)` tag on the difference ([Labels](#labels) → (fcst) tag). The legend adds a **Forecast** entry and the tooltip says `(forecast)`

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
│ Date  ──► 'Date'     │        │ Plan date                │
│ Amount               │        │ Actual date   (blank if  │
└──────────────────────┘        │                not done) │
                                │ Forecast date            │
                                │ Status date              │
                                └──────────────────────────┘
```

| Chart | Category | Start | End | End forecast |
|---|---|---|---|---|
| Revenue, last year vs this year | `Sales[Region]` | `[Revenue PY]` | `[Revenue]` | — |
| Milestones, plan vs actual | `Projects[Milestone]` | `Plan date` (Earliest) | `Actual date` (Latest) | `Forecast date` (Latest) |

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
| Better when End is (dates) | Earlier | Earlier: finishing before plan is good. Later: a later End is good |
| On-target tolerance (%) (numbers) | 2 | Rows within ± this % change are on target |
| On-target tolerance (dates) | 3 | In the date unit below |
| Difference label (numbers) | Percent | Percent (`+8.3%`) or Absolute (`+$1.4M`, in End's format) |
| Date unit (dates) | Calendar days | Calendar days, Business days (Monday to Friday) or Weeks |

Numbers are always judged on the % change, whichever label you show. A Start of 0 has no %: the label shows `n/a` and the row is judged on the direction of the change.

### Rows

| Setting | Default | What it does |
|---|---|---|
| Sort by | Data order | Data order, Difference (worst first), Start value, End value or Category A–Z |
| Row height | Auto | Auto fits the rows to the visual's height (28–120 px each). Fixed shows **Height (px)** (default 92, 28–160) |
| Name width | Auto | Auto sizes to the longest name (up to 40 % of the width). Fixed shows **Width (px)** (default 280, 80–600) |
| Alternate row background | Off | Faint banding on every other row |

When the rows don't fit, the row area scrolls; the axis, legend and summary stay put.

### Dots and line

| Setting | Default | What it does |
|---|---|---|
| Dot size (px) | 14 | 6–28. The end dot is 2 px larger |
| Line width (px) | 6 | 2–18 |
| Line opacity (%) | 55 | 10–100 |
| Start dot | Hollow | Hollow ring or Filled |
| Forecast end dot | Hollow dashed | Hollow dashed, or Filled, dashed line |

When Start and End are equal, the row shows a single ring.

### Labels

| Setting | Default | What it does |
|---|---|---|
| Values at dots | Off | The start and end values above the dots. The start value gives way when the two would overlap |
| Difference | On | The difference label after the right-most dot (before the left-most one when it doesn't fit), in the status colour |
| (fcst) tag | On | Adds `(fcst)` to the difference of forecast rows |
| Summary line | On | The status counts under the rows |

### Axis

| Setting | Default | What it does |
|---|---|---|
| Position | Bottom | Bottom or Top |
| Gridlines | On | Dashed lines at each tick. Numbers: the 0 line is solid |
| Start at zero (numbers) | Off | Extends the scale to 0 |
| Date ticks (dates) | Auto | Auto (up to 10 weeks: weekly, up to 18 months: monthly, else quarterly), Week, Month or Quarter |
| Today line (dates) | On | Uses the [Reference date](#reference-date) measure, or today's date when it is blank |
| Today label (dates) | Today | Text of the line's label, shown with its date, e.g. `Today · 8 Dec` |

### Legend

| Setting | Default | What it does |
|---|---|---|
| Show | On | The start dot, End · good, End · bad, Forecast (when a row is forecast) and the Today line, named after your measures, e.g. `Revenue · higher` |
| Position | Top right | Top left, Top right, Bottom left or Bottom right |

### Colours

| Setting | Default | What it does |
|---|---|---|
| Preset | Green / red | Green / red, Blue / orange (colour-blind safe), Accent / grey or Custom |
| Good, Bad, On target, Start dot | — | Colour pickers, shown when Preset is Custom |

### Text sizes

| Setting | Default | Range |
|---|---|---|
| Legend | 15 | 10–28 |
| Row names | 17 | 11–32 |
| Value labels | 13 | 9–24 |
| Difference labels | 16 | 10–32 |
| Axis labels | 14 | 9–24 |
| Summary | 15 | 10–28 |

### Interaction (format card)

| Setting | Default | What it does |
|---|---|---|
| Dim others (%) | 30 | 10–60. Opacity of rows that are not selected or highlighted |

---

## Interaction

- **Hover a row** — tooltip with Start, End (`(forecast)` when it is), Difference, Status and your [Tooltips](#tooltips) fields
- **Click a row** — filters or highlights other visuals by that category; the other rows dim. Ctrl+click adds rows; click the same row or empty space to clear
- **Right-click** — Power BI's menu: Drill through, Include, Exclude, Copy
- **Other visuals** — filter this one, or highlight it: rows without highlighted data dim
- **Keyboard** — Tab into the rows, ↑ ↓ between rows, Enter or Space to select, Esc to clear, Shift+F10 for the menu
- **Data changes** — rows slide to their new position and the dots move to their new values (skipped when Windows' reduce-motion is on, or above 100 rows)

---

## Common gotchas

- **"My date column shows as numbers or a mismatch message"** → Power BI put it in the well as **Count**. Open its drop-down and pick **Earliest** or **Latest**.
- **"Start and End must both be numbers or both be dates"** → one well holds a number and the other a date. Use two measures of the same type.
- **"Some rows are missing"** → a row needs both Start and End (or an End forecast). The summary line counts them: `1 row hidden (missing values)`.
- **"A row is grey although it changed"** → it is inside the [On-target tolerance](#comparison). Lower the tolerance to 0 to colour every change.
- **"Everything is red after a good year"** → check [Better when End is](#comparison): Lower suits costs and defects, Higher suits revenue.
- **"Names and labels disappeared"** → below 280 px wide the visual shows the dots only. Names stay in the tooltip.
- **"A scrollbar appeared"** → the rows can't fit at 28 px each, or Row height is Fixed. Filter the categories or make the visual taller.

---

## Tips

- **Projects look** — Start = Plan date, End = Actual date, End forecast = Forecast date, Sort by Difference (worst first), Date unit Business days
- **Year-on-year look** — Start = Revenue PY, End = Revenue, Difference label Percent, Values at dots on
- **Costs** — Better when End is Lower, so savings show green
- **Colour-blind readers** — Colours → Preset Blue / orange
- **High contrast** — Windows high-contrast themes are applied automatically; the selected row gets an outline instead of dimming the others
- **Bookmarks** — keep and restore the selection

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
| `start` | Start | A measure or an aggregated column | 1 | ✅ |
| `end` | End | A measure or an aggregated column | 1 | ✅ |
| `endForecast` | End forecast | A measure or an aggregated column | 1 | ⚪ |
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
| `comparison.dateUnit` | Date unit | `days`, `business`, `weeks` | `days` |
| `rows.sortBy` | Sort by | `data`, `diff`, `start`, `end`, `category` | `data` |
| `rows.heightMode` | Row height | `auto`, `fixed` | `auto` |
| `rows.height` | Height (px), when fixed | 28–160 | 92 |
| `rows.nameWidthMode` | Name width | `auto`, `fixed` | `auto` |
| `rows.nameWidth` | Width (px), when fixed | 80–600 | 280 |
| `rows.zebra` | Alternate row background | true / false | false |
| `shapes.dotSize` | Dot size (px) | 6–28 | 14 |
| `shapes.lineWidth` | Line width (px) | 2–18 | 6 |
| `shapes.lineOpacity` | Line opacity (%) | 10–100 | 55 |
| `shapes.startStyle` | Start dot | `hollow`, `filled` | `hollow` |
| `shapes.forecastStyle` | Forecast end dot | `hollowDashed`, `filledDashed` | `hollowDashed` |
| `labels.showValues` | Values at dots | true / false | false |
| `labels.showDiff` | Difference | true / false | true |
| `labels.showForecastTag` | (fcst) tag | true / false | true |
| `labels.showSummary` | Summary line | true / false | true |
| `axis.position` | Position | `bottom`, `top` | `bottom` |
| `axis.gridlines` | Gridlines | true / false | true |
| `axis.startAtZero` | Start at zero (numbers) | true / false | false |
| `axis.dateTicks` | Date ticks | `auto`, `week`, `month`, `quarter` | `auto` |
| `axis.showReference` | Today line | true / false | true |
| `axis.referenceLabel` | Today label | Any text | `Today` |
| `legend.show` | Show | true / false | true |
| `legend.position` | Position | `TopLeft`, `TopRight`, `BottomLeft`, `BottomRight` | `TopRight` |
| `colors.preset` | Preset | `greenRed`, `blueOrange`, `accentGrey`, `custom` | `greenRed` |
| `colors.good` | Good, when Preset is custom | Colour | `#34d399` |
| `colors.bad` | Bad, when Preset is custom | Colour | `#f87171` |
| `colors.onTarget` | On target, when Preset is custom | Colour | `#a3adbd` |
| `colors.start` | Start dot, when Preset is custom | Colour | `#8b97aa` |
| `text.legendSize` | Legend | 10–28 | 15 |
| `text.namesSize` | Row names | 11–32 | 17 |
| `text.valuesSize` | Value labels | 9–24 | 13 |
| `text.diffSize` | Difference labels | 10–32 | 16 |
| `text.axisSize` | Axis labels | 9–24 | 14 |
| `text.summarySize` | Summary | 10–28 | 15 |
| `interaction.dimOpacity` | Dim others (%) | 10–60 | 30 |

How each kind of value is written:

| Kind | JSON |
|---|---|
| Text or choice | `{ "expr": { "Literal": { "Value": "'diff'" } } }` (single quotes inside the string) |
| Number | `{ "expr": { "Literal": { "Value": "5D" } } }` |
| True / false | `{ "expr": { "Literal": { "Value": "true" } } }` |
| Colour | `{ "solid": { "color": { "expr": { "Literal": { "Value": "'#34d399'" } } } } }` |

### Example

The `visual` part of a `visual.json`: milestones, plan vs actual with a forecast, worst first, 5 business days of tolerance. Here `Actual Finish` and `Forecast Finish` are measures, and `Plan date` is a column set to Earliest.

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
              "Expression": { "Column": { "Expression": { "SourceRef": { "Entity": "Projects" } }, "Property": "Plan date" } },
              "Function": 3
            }
          },
          "queryRef": "Min(Projects.Plan date)",
          "nativeQueryRef": "Earliest Plan date",
          "displayName": "Plan"
        }]
      },
      "end": {
        "projections": [{
          "field": { "Measure": { "Expression": { "SourceRef": { "Entity": "Projects" } }, "Property": "Actual Finish" } },
          "queryRef": "Projects.Actual Finish",
          "nativeQueryRef": "Actual Finish",
          "displayName": "Actual"
        }]
      },
      "endForecast": {
        "projections": [{
          "field": { "Measure": { "Expression": { "SourceRef": { "Entity": "Projects" } }, "Property": "Forecast Finish" } },
          "queryRef": "Projects.Forecast Finish",
          "nativeQueryRef": "Forecast Finish",
          "displayName": "Forecast"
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
