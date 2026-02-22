# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

Power BI project for **PwC Deals Analytics** — staffing and utilization reporting on Microsoft Fabric / Power BI projects run during and after M&A transactions. The repo contains:

- `dummy-data/` — Norwegian-locale CSV files and the Python generator that produces them
- `deals/` — a Power BI project file (`.pbip`) with a semantic model and report

---

## Regenerating dummy data

```bash
python dummy-data/_generate.py
```

This overwrites all CSVs in `dummy-data/`. The generator uses `random.seed(42)` so output is deterministic. After regenerating, open `dummydeals.pbip` in Power BI Desktop and **Refresh** to pick up changes.

---

## CSV format

All CSVs use **Norwegian locale** format:
- Delimiter: `;` (semicolon)
- Decimal separator: `,` (comma)
- Encoding: UTF-8 with BOM (`utf-8-sig`) — required for Power BI on Norwegian Windows

Numeric columns in the generator must go through the `n()` helper (replaces `.` with `,`). The Power Query M steps in `fact_utilization.tmdl` use `Table.TransformColumnTypes(..., "nb-NO")` to parse them back to numbers.

---

## Key naming conventions

| Entity | Pattern | Example |
|---|---|---|
| Dim table files | `dim_<name>.csv` / `dim_<name>.tmdl` | `dim_employee.csv` |
| Fact table files | `fact_<name>.csv` / `fact_<name>.tmdl` | `fact_utilization.csv` |
| Surrogate keys | `dim_<tablename>_key` | `dim_employee_key` |
| Key values | MD5 hash of natural key | `hashlib.md5("EMP001")` |

---

## Semantic model architecture

**Format**: Power BI Project (`.pbip`) with TMDL (Tabular Model Definition Language) files. Each table is its own `.tmdl` file under `deals/dummydeals.SemanticModel/definition/tables/`.

**Schema** (star schema):

```
fact_utilization  ──→  dim_date        (via dim_date_key)
                  ──→  dim_employee    (via dim_employee_key)
                  ──→  dim_project     (via dim_project_key)
                  ──→  dim_role        (via dim_role_key)
dim_client        ──→  dim_project     (via dim_client_key, bothDirections)
```

**Grain**: `fact_utilization` is one row per employee × project × week.

**Measures** live in the calculated table `'Deals measures'` (`Deals measures.tmdl`). All measures reference columns by their full table name, e.g. `'fact_utilization'[actual_hours]`.

**Key model settings** (`model.tmdl`):
- `culture: en-US` (display culture)
- `sourceQueryCulture: nb-NO` (data source / locale for number parsing)
- Time intelligence is enabled (`__PBI_TimeIntelligenceEnabled = 1`)

---

## Editing TMDL files

TMDL files use **CRLF line endings** and **tab indentation**. The Edit tool often fails to match content due to CRLF. Use a Python script with binary file reads/writes when making programmatic changes:

```python
with open(path, "rb") as f: content = f.read().decode("utf-8")
content = content.replace(old, new)
with open(path, "wb") as f: f.write(content.encode("utf-8"))
```

TMDL indentation levels (tabs):
- `table` → 0 tabs
- `column` / `measure` / `partition` → 1 tab
- properties (`dataType`, `formatString`, `lineageTag`) → 2 tabs
- M query source lines → 4 tabs + 4 spaces

Multiline DAX measures:
```tmdl
	measure 'My Measure' =
			CALCULATE(
			    [Base Measure],
			    FILTER(...)
			)
		formatString: #,##0.0
		lineageTag: <uuid>
```

---

## Adding a new measure

Add it to `deals/dummydeals.SemanticModel/definition/tables/Deals measures.tmdl`. Each measure needs a unique `lineageTag` (any valid UUID). Format strings follow DAX conventions: `#,##0.0` for hours, `0.0%` for rates, `€ #,##0` for revenue.

---

## Data model details

**`fact_utilization` numeric columns** (`dataType: double`, converted with `"nb-NO"` locale in M):
`planned_hours`, `actual_hours`, `billable_hours`, `utilization_pct` (0–100 scale), `revenue_eur`

**`dim_date`** is at **weekly grain** (ISO Monday dates). `week_start_date` is the date column. Fiscal year runs July–June (`FY2023/24` format). Time intelligence functions (`TOTALYTD`, `SAMEPERIODLASTYEAR`) reference `'dim_date'[week_start_date]`.

**`dim_employee`**: Tord Fongaard (`EMP001`) is `line_manager` for all employees; his own manager is Silje Pettersen (`EMP012`). All employees have `engagement_manager = 'Tord Fongaard'` on every project.
