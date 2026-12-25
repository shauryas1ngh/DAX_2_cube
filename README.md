# dax2cube

An environment where an LLM agent converts **Power BI / Analysis Services DAX
measures** into **Cube (cube-core) data model YAML**, and is scored by whether
the Cube measures return the **same numbers** as the original DAX measures in
the same query contexts.

The environment serves three uses with one verifier:

| Use | What you run | What you get |
| --- | --- | --- |
| **Migration** | The agent against your real Power BI models | Draft Cube measures, each with a pass/fail report against DAX, ready for human review |
| **Evaluation** | A fixed task set against one or more models or prompts | Accuracy by difficulty tier and by DAX feature, plus a failure taxonomy |
| **Training (RL)** | The environment behind a `reset` / `step` interface | A deterministic, hard-to-game reward for each episode |

The core idea: **DAX is the oracle, numbers are the judge.** We never ask an
LLM whether a translation "looks right". We run the DAX once against the
Microsoft engine, cache the results, run the agent's Cube model on the same
data, and compare the results cell by cell, under many filter contexts, on two
different snapshots of the data.

> **Status.** This README is the design and operating spec for the repo. Paths,
> commands and file formats below are the contract the code implements. The
> [Build checklist](#build-checklist) at the end tracks what is still missing.

---

## Table of contents

1. [Why this is hard](#why-this-is-hard)
2. [How it works](#how-it-works)
3. [Repository layout](#repository-layout)
4. [Prerequisites](#prerequisites)
5. [Quickstart](#quickstart)
6. [Stage 1: Extract the DAX model](#stage-1-extract-the-dax-model)
7. [Stage 2: Export the data snapshots](#stage-2-export-the-data-snapshots)
8. [Stage 3: Generate probes](#stage-3-generate-probes)
9. [Stage 4: Run the DAX oracle](#stage-4-run-the-dax-oracle)
10. [Stage 5: Scaffold the Cube model](#stage-5-scaffold-the-cube-model)
11. [Stage 6: Build tasks](#stage-6-build-tasks)
12. [The agent episode](#the-agent-episode)
13. [Agent tools](#agent-tools)
14. [Output contract](#output-contract)
15. [Verification pipeline](#verification-pipeline)
16. [Result comparison rules](#result-comparison-rules)
17. [Reward](#reward)
18. [Anti-reward-hacking](#anti-reward-hacking)
19. [DAX → Cube translation playbook](#dax--cube-translation-playbook)
20. [Semantic gotchas](#semantic-gotchas)
21. [Difficulty tiers and curriculum](#difficulty-tiers-and-curriculum)
22. [Running evaluations](#running-evaluations)
23. [Using it for RL training](#using-it-for-rl-training)
24. [Using it for real migrations](#using-it-for-real-migrations)
25. [Configuration reference](#configuration-reference)
26. [Scaling the Cube sandbox](#scaling-the-cube-sandbox)
27. [Data handling and security](#data-handling-and-security)
28. [Troubleshooting](#troubleshooting)
29. [Glossary](#glossary)
30. [Build checklist](#build-checklist)

---

## Why this is hard

DAX and Cube both "define measures", but they compute them in different ways:

- **DAX measures run inside a filter context** set by the report: slicers,
  rows, columns and visual filters. `CALCULATE` rewrites that context, and
  `ALL`, `ALLEXCEPT`, `REMOVEFILTERS`, `KEEPFILTERS` and `USERELATIONSHIP`
  manipulate it. Cube measures are SQL aggregates grouped by whatever
  dimensions the query asks for. Changing the context in Cube needs specific
  constructs: measure `filters`, `rolling_window`, and multi-stage `time_shift`,
  `group_by`, `reduce_by` and `add_group_by`.
- **Totals are not sums.** A DAX grand total is the measure evaluated in the
  total's own context. A translation can be correct at every row and wrong at
  the total, or the other way round.
- **Iterators with context transition** (`SUMX(VALUES(Customer[Id]), [Sales])`)
  aggregate an aggregate. In Cube that becomes a nested (multi-stage)
  aggregation, not a plain `sum`.
- **BLANK is not NULL is not 0.** `DISTINCTCOUNT` counts BLANK as a value, SQL
  `COUNT(DISTINCT)` doesn't. `DIVIDE` returns BLANK where SQL raises an error or
  returns NULL.
- **Strings compare case-insensitively in VertiPaq.** SQL engines are usually
  case-sensitive.
- **Time intelligence** depends on a marked date table, continuous dates,
  fiscal year ends and week starts. Cube uses its own time-dimension
  granularities and time zone handling.

A model that writes plausible YAML scores near zero here unless the numbers
match. That is intended.

---

## How it works

```mermaid
flowchart TD
  subgraph offline["Offline, once per source model (needs the Microsoft engine)"]
    direction TB
    pbi[("PBIP / TMDL / model.bim / live XMLA")] --> ext["extract: tables, columns, relationships, measures, dependencies"]
    pbi --> snapA["export snapshot A: model tables to Parquet"]
    snapA --> snapB["perturb: snapshot B with the same schema and different values"]
    ext --> probes["generate probes: query contexts per measure"]
    probes --> oracle["DAX oracle: EVALUATE SUMMARIZECOLUMNS on A and on B"]
    snapB -. "refresh the model on B" .-> oracle
    oracle --> gold[("golden results: Parquet per probe and snapshot")]
    ext --> scaffold["scaffold Cube model: cubes, dimensions, joins, column_map"]
    scaffold --> ref["reference solutions (human-written)"]
    ref --> solv{"solvability check: reference passes 100%?"}
    gold --> solv
    solv -- yes --> tasks[("tasks/*.yaml")]
  end
  subgraph online["Online, per episode (no Microsoft engine)"]
    direction TB
    t["task"] --> agent{"LLM agent"}
    agent -- "tool calls" --> tools["read_dax_model, read_file, write_file, compile, cube_query, run_sql, check_visible_probes"]
    tools --> agent
    agent -- "submit" --> verify["verifier: parse, compile, integrity, probes on A and B (hidden)"]
    verify --> reward[("reward + report")]
  end
  tasks --> t
  gold --> verify
```

Two design choices matter most:

1. **The oracle runs offline and is cached.** DAX only runs on the Microsoft
   engine (Power BI Desktop, the Power BI / Fabric XMLA endpoint, SSAS Tabular,
   Azure AS). Episodes never touch it, so training and evals run on Linux with
   only DuckDB and Cube.
2. **Every measure is checked under many contexts on two data snapshots.** The
   agent can see and test against a few probes on snapshot A only. Scoring uses
   hidden probes on A and B. A model that hard-codes values, overfits to the
   visible probes, or games one dataset fails on B.

---

## Repository layout

```text
dax2cube/
├── README.md
├── pyproject.toml                  # uv-managed; Python 3.11+
├── uv.lock
├── Makefile                        # make up / down / test / eval / validate
├── docker-compose.yml              # Cube (pinned) + optional Postgres
├── env.yaml                        # environment configuration (see reference)
├── .env.example                    # secrets: model API keys, Power BI creds, CUBEJS_API_SECRET
│
├── dax2cube/                       # Python package
│   ├── cli.py                      # `dax2cube ...` entry point
│   ├── extract/
│   │   ├── tmdl.py                 # PBIP/TMDL → model.json
│   │   ├── bim.py                  # model.bim (TMSL JSON) → model.json
│   │   ├── xmla.py                 # live model via DMVs (INFO.* / $SYSTEM.TMSCHEMA_*)
│   │   └── dependencies.py         # measure → measure / column dependency graph
│   ├── snapshot/
│   │   ├── export.py               # model tables → Parquet (snapshot A)
│   │   └── perturb.py              # snapshot A → snapshot B
│   ├── probes/
│   │   ├── generate.py             # probe grid per measure
│   │   ├── render_dax.py           # probe → DAX query text
│   │   └── render_cube.py          # probe → Cube /v1/load JSON
│   ├── oracle/
│   │   ├── run.py                  # runs DAX, writes gold Parquet
│   │   ├── backends/
│   │   │   ├── rest_execute_queries.py   # Power BI REST executeQueries
│   │   │   ├── adomd.py                  # ADOMD.NET via pythonnet/pyadomd (Windows, Desktop/SSAS/XMLA)
│   │   │   └── sempy.py                  # Fabric notebooks: sempy.fabric.evaluate_dax
│   ├── scaffold/
│   │   ├── generate.py             # model.json → cubes/*.yml + column_map.yaml
│   │   └── naming.py               # DAX names → snake_case Cube members
│   ├── env/
│   │   ├── episode.py              # reset/step, budgets, workspace lifecycle
│   │   ├── tools.py                # tool implementations + JSON schemas
│   │   ├── sandbox.py              # per-episode workspace + Cube tenant
│   │   └── prompts.py              # system prompt assembly
│   ├── verify/
│   │   ├── parse.py                # YAML + schema validation
│   │   ├── compile.py              # Cube compile (node) / /v1/meta
│   │   ├── integrity.py            # anti-hacking checks
│   │   ├── compare.py              # result alignment + tolerance
│   │   ├── reward.py               # score aggregation
│   │   └── report.py               # per-episode JSON + Markdown report
│   ├── adapters/
│   │   ├── openai_tools.py         # generic tool-calling loop
│   │   ├── http_server.py          # HTTP env server for external RL trainers
│   │   └── gym.py                  # reset/step wrapper for RL frameworks
│   └── evals/
│       ├── run.py                  # batch evaluation
│       └── aggregate.py            # tables, taxonomy, regressions
│
├── tools/
│   └── cube_compile.js             # compiles a model dir with @cubejs-backend/schema-compiler, prints JSON errors
│
├── prompts/
│   ├── system.md                   # agent system prompt
│   └── playbook.md                 # DAX→Cube mapping, shown to the agent (generated from this README's playbook)
│
├── models/                         # one folder per source Power BI model
│   └── <model_id>/
│       ├── source/                 # PBIP/TMDL or model.bim (gitignored if confidential)
│       ├── model.json              # extracted semantic model
│       ├── data/
│       │   ├── a/<table>.parquet   # snapshot A
│       │   └── b/<table>.parquet   # snapshot B
│       ├── warehouse_a.duckdb      # built from data/a
│       ├── warehouse_b.duckdb      # built from data/b
│       ├── scaffold/
│       │   ├── model/cubes/*.yml   # cubes with dimensions + joins, no translated measures
│       │   └── column_map.yaml     # DAX column → Cube member (+ granularity, key transform)
│       ├── probes/<measure_slug>.yaml
│       ├── gold/{a,b}/<probe_id>.parquet
│       └── reference/              # human-written correct Cube measures (solvability)
│
├── tasks/
│   ├── <model_id>/<task_id>.yaml
│   └── splits/{train,dev,test}.txt # split BY MODEL, never by measure
│
├── runs/                           # eval / training outputs (gitignored)
│   └── <run_id>/<task_id>/{transcript.jsonl, workspace/, report.json, report.md}
│
└── tests/
    ├── test_compare.py             # BLANK/NULL, tolerance, alignment
    ├── test_render.py              # probe → DAX / Cube rendering
    ├── test_integrity.py
    └── fixtures/
```

---

## Prerequisites

| Need | For | Notes |
| --- | --- | --- |
| Python 3.11+ and [uv](https://docs.astral.sh/uv/) | Everything | `uv sync` |
| Docker with Compose v2 | Cube sandbox | |
| Node.js 20+ | `tools/cube_compile.js` fast compile path | Installs `@cubejs-backend/schema-compiler` at the **same version** as the Cube image |
| DuckDB | Warehouses for snapshots A and B | Bundled through the Python package and Cube's DuckDB driver |
| **A DAX engine** (one of the below) | **Oracle stage only** | Not needed for episodes |
| ↳ Power BI REST `executeQueries` | Cross-platform | Needs a dataset published to the Power BI service and Build permission. Has row/value limits per call (see [Stage 4](#stage-4-run-the-dax-oracle)) |
| ↳ XMLA endpoint (Premium / PPU / Fabric capacity) | Large models, DMV extraction | ADOMD.NET, or `sempy` inside Fabric notebooks |
| ↳ Power BI Desktop (Windows) | Local, offline | Desktop hosts a local AS instance on a dynamic port. Connect with ADOMD.NET |
| ↳ SSAS Tabular / Azure Analysis Services | Existing AS estates | ADOMD.NET |
| An LLM endpoint | Agent | Any provider with tool calling. Configure in `env.yaml` |

**Pin Cube to the version you run in production.** The point is that converted
measures deploy as-is. Set the image tag in `docker-compose.yml` and the
`@cubejs-backend/schema-compiler` version in `tools/package.json` to the same
version, and record it in `env.yaml: cube.version`. Multi-stage measures need
the Tesseract SQL planner (`CUBEJS_TESSERACT_SQL_PLANNER=true`) on most 1.x
versions. Check the docs for your pinned version.

---

## Quickstart

This uses the bundled sample model `adventureworks_sales`. Its gold results are
already in the repo, so no DAX engine is needed.

```bash
git clone <this repo> && cd dax2cube
cp .env.example .env               # set LLM_API_KEY and CUBEJS_API_SECRET
uv sync
make up                            # starts Cube (multi-tenant) against the DuckDB warehouses
uv run dax2cube validate --model adventureworks_sales
                                   # reference solutions must pass 100% on A and B
uv run dax2cube episode --task adventureworks_sales/t1_gross_margin_pct --model <provider:model>
                                   # one episode, streams tool calls, prints the report
uv run dax2cube eval --split dev --model <provider:model> --runs 3
                                   # batch eval → runs/<run_id>/summary.md
```

To add your own Power BI model, run stages 1–6 below, in order:

```bash
uv run dax2cube extract   --model sales_emea --pbip ./models/sales_emea/source
uv run dax2cube snapshot  --model sales_emea --source rest --dataset-id <guid>
uv run dax2cube perturb   --model sales_emea
uv run dax2cube probes    --model sales_emea
uv run dax2cube oracle    --model sales_emea --backend rest --dataset-id <guid> --snapshot a
uv run dax2cube oracle    --model sales_emea --backend rest --dataset-id <guid-of-B-copy> --snapshot b
uv run dax2cube scaffold  --model sales_emea
uv run dax2cube tasks     --model sales_emea
uv run dax2cube validate  --model sales_emea
```

---

## Stage 1: Extract the DAX model

`dax2cube extract` turns the source model into `models/<model_id>/model.json`.
It is the only representation of the Power BI model that the agent and the
rest of the pipeline read.

### Accepted sources

| Source | Flag | Notes |
| --- | --- | --- |
| **PBIP project with TMDL** (preferred) | `--pbip <dir>` | Reads `*.SemanticModel/definition/**/*.tmdl`. Plain text and diff-friendly |
| `model.bim` (TMSL JSON) | `--bim <file>` | From PBIP (older format), Tabular Editor, or SSAS projects |
| Live model over XMLA | `--xmla <conn str>` | Queries `INFO.TABLES()`, `INFO.COLUMNS()`, `INFO.MEASURES()`, `INFO.RELATIONSHIPS()` (or `$SYSTEM.TMSCHEMA_*` DMVs on older engines) |
| `.pbix` | Not supported directly | Open it in Power BI Desktop and **File → Save as → Power BI project (.pbip)** with TMDL enabled |

A TMDL measure looks like this:

```tmdl
table Sales
    measure 'Total Sales' = SUM ( Sales[SalesAmount] )
        formatString: \$#,0.00
        displayFolder: Revenue

    measure 'Sales PY' =
            CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
        formatString: \$#,0.00
```

### `model.json` schema

```jsonc
{
  "model_id": "sales_emea",
  "compatibility_level": 1600,
  "culture": "en-US",
  "tables": [
    {
      "name": "Sales",
      "kind": "fact",                       // fact | dimension | date | calculated | parameter | calc_group (heuristic, editable)
      "is_hidden": false,
      "is_date_table": false,               // dataCategory: Time / "Mark as date table"
      "columns": [
        {
          "name": "SalesAmount",
          "data_type": "decimal",           // int64 | double | decimal (Currency) | string | boolean | dateTime
          "is_calculated": false,
          "expression": null,               // DAX for calculated columns
          "source_column": "SalesAmount",
          "sort_by": null,
          "is_key": false
        }
      ]
    }
  ],
  "relationships": [
    {
      "from": "Sales[OrderDateKey]",        // many side
      "to": "'Date'[DateKey]",              // one side
      "cardinality": "many_to_one",         // many_to_one | one_to_one | many_to_many
      "cross_filter": "single",             // single | both
      "is_active": true
    }
  ],
  "measures": [
    {
      "name": "Sales PY",
      "table": "Sales",                     // home table (display only, DAX measures are global)
      "expression": "CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )",
      "format_string": "$#,0.00",
      "display_folder": "Revenue",
      "description": null,
      "is_hidden": false,
      "depends_on_measures": ["Total Sales"],
      "depends_on_columns": ["'Date'[Date]"],
      "dax_features": ["CALCULATE", "SAMEPERIODLASTYEAR"]   // drives tiering + per-feature metrics
    }
  ],
  "calculation_groups": [],
  "roles": []                               // RLS roles: recorded, out of scope for v1
}
```

### Dependency parsing

`dependencies.py` tokenizes DAX: strings, comments, `'Quoted Table'[Col]`,
`Table[Col]`, `[Name]` and function calls. It does not fully parse DAX. The
rules:

- `Table[Col]` / `'Table'[Col]` → column reference.
- An unqualified `[Name]` that matches a measure → measure reference.
  Otherwise it's a column in row context. Record it as `unresolved_bracket` and
  warn.
- `VAR x = ... RETURN` names are local. Don't record them.
- Function names (uppercased) → `dax_features`.

Measures form a DAG. Cycles are an extraction error. Tasks are built in
topological order, so a measure's dependencies already exist in the scaffold
or the reference solution (see [Stage 6](#stage-6-build-tasks)).

---

## Stage 2: Export the data snapshots

DAX and Cube must read **identical rows**. The Power BI model's tables are the
output of Power Query, not the raw warehouse tables, so export from the model
itself.

### Snapshot A (real data)

```bash
uv run dax2cube snapshot --model sales_emea --source rest --dataset-id <guid>
```

For every non-calculated table:

```dax
EVALUATE 'Sales'
```

The query is paged by key ranges to stay under backend limits. The result is
written to `models/<id>/data/a/<table>.parquet` and loaded into
`warehouse_a.duckdb` as `main.<snake_table>`.

**Calculated columns** are controlled by `env.yaml: tasks.calculated_columns`:

- `materialized` (default): the exported values become physical columns. The
  agent may use them. This matches a migration where calculated columns move
  into the warehouse or dbt.
- `must_translate`: these columns are dropped from the warehouse. Tasks that
  depend on them also require translating the column, usually into a Cube
  dimension with a SQL expression.

**Calculated tables, field parameters and calculation-group tables** are not
exported. Tasks that need them are marked `expected_status: unsupported` unless
a reference solution exists.

Types are mapped explicitly:

| Tabular | Parquet / DuckDB | Note |
| --- | --- | --- |
| Int64 | BIGINT | |
| Double | DOUBLE | |
| Decimal (Currency) | DECIMAL(19,4) | Fixed 4 decimals in VertiPaq. Keep it, don't turn it into DOUBLE |
| String | VARCHAR | See [case sensitivity](#semantic-gotchas) |
| DateTime | TIMESTAMP (no tz) | Never TIMESTAMPTZ |
| Boolean | BOOLEAN | |
| BLANK | NULL | |

### Snapshot B (perturbed data)

```bash
uv run dax2cube perturb --model sales_emea --seed 17
```

Snapshot B has the same schema, keys and referential integrity as A, with
different values. Hidden probes run on both snapshots. A model that fits
snapshot A (hard-coded numbers, filters that happen to match) fails on B.

Perturbations (configurable in `env.yaml: perturb`):

- **Numeric measures columns:** multiply each value by a random factor in
  `[0.5, 1.5]`. Keep the sign, the scale, and the NULL/zero pattern of 5% of
  rows.
- **Fact rows:** drop 10% and duplicate 10% with new surrogate keys.
- **Dates on fact tables:** shift each row by a random number of days inside
  the date table's range. Keep the range, and keep at least one leap day and
  one empty month if A has them.
- **Categorical foreign keys:** reassign 10% to other existing keys.
- **Edge cases injected on purpose:** at least one orphan foreign key (DAX puts
  it in the blank member), one NULL in each nullable measure column, one pair
  of strings that differ only by case if the model's culture is
  case-insensitive, and one division by zero for every `DIVIDE` measure.
- Dimension and date tables keep their rows, apart from the injected cases.

**The oracle must run on B too.** Publish a copy of the semantic model whose
partitions point at snapshot B (for PBIP: change the data source parameter to
the B location, then publish and refresh), and pass its dataset ID with
`--snapshot b`. B gold results are never shown to the agent.

---

## Stage 3: Generate probes

A **probe** is one query context: the measures, the grouping columns, the
filters and, optionally, a time grain. It is written in terms of the **DAX
model**, then rendered both to DAX (for the oracle) and to a Cube query (for
the verifier).

```yaml
# models/sales_emea/probes/sales_py.yaml
measure: "Sales PY"
probes:
  - id: sales_py/total
    visibility: visible            # visible | hidden
    group_by: []
    filters: []
  - id: sales_py/by_year_category
    visibility: visible
    group_by: ["'Date'[Year]", "Product[Category]"]
    filters: []
  - id: sales_py/by_month_bikes_2024
    visibility: hidden
    group_by: ["'Date'[Year]", "'Date'[MonthNumber]"]
    filters:
      - { column: "Product[Category]", op: in, values: ["Bikes"] }
      - { column: "'Date'[Year]", op: in, values: [2024] }
  - id: sales_py/by_customer_country_top
    visibility: hidden
    group_by: ["Customer[Country]"]
    filters:
      - { column: "Customer[Country]", op: not_in, values: ["(Blank)"] }
```

### Grid generation

For each measure, `generate.py` builds:

1. **Grand total**: no group-by, no filters. This catches errors in
   non-additive totals.
2. **One group-by per dimension reachable from the measure's columns**, up to
   `probes.max_single_dims`.
3. **Two-way group-bys**: random pairs, up to `probes.max_pairs`.
4. **Filtered variants**: filter on one value, on several values, on an
   attribute of another dimension, and on a value that doesn't exist (the
   result should be empty or BLANK).
5. **Time grains** for measures with time-intelligence features: year,
   quarter, month and day (day only when the date table is continuous).
   Includes ranges that start mid-year and cross a fiscal year boundary.
6. **Context-sensitive probes** for `ALL*` / `REMOVEFILTERS` / `KEEPFILTERS` /
   `ALLSELECTED`: group by and filter **the same column the measure clears**.
   That is the only way to tell "% of total" from "% of filtered total".

By default 3 probes per measure are `visible` and the rest are `hidden`
(`probes.visible_per_measure`). Visible probes are always the grand total, one
group-by and one filter.

Drop probes whose gold result has more than `probes.max_rows` rows (default
2,000) or is entirely BLANK. They make poor signal.

### Rendering to DAX

```dax
EVALUATE
SUMMARIZECOLUMNS (
    'Date'[Year],
    'Date'[MonthNumber],
    TREATAS ( { "Bikes" }, 'Product'[Category] ),
    TREATAS ( { 2024 }, 'Date'[Year] ),
    "v", [Sales PY]
)
ORDER BY 'Date'[Year], 'Date'[MonthNumber]
```

- Filters are table arguments (`TREATAS`, or `FILTER(ALL(col), …)` for `not_in`
  and ranges). They behave like slicers. Don't wrap the measure in
  `CALCULATE`.
- The grand total is `EVALUATE ROW("v", [Sales PY])`, with filters applied
  through `CALCULATETABLE(ROW(...), <filters>)`.
- **`SUMMARIZECOLUMNS` drops rows where every measure is BLANK.** The verifier
  applies the same rule to Cube output. See
  [comparison rules](#result-comparison-rules).

### Rendering to Cube

The same probe becomes a `/cubejs-api/v1/load` query, built with
`scaffold/column_map.yaml`:

```json
{
  "measures": ["sales.sales_py"],
  "dimensions": [],
  "timeDimensions": [
    { "dimension": "sales.order_date", "granularity": "month",
      "dateRange": ["2024-01-01", "2024-12-31"] }
  ],
  "filters": [
    { "member": "products.category", "operator": "equals", "values": ["Bikes"] }
  ],
  "timezone": "UTC",
  "limit": 50000
}
```

The Cube member for the measure comes from the agent's
[`mapping.yaml`](#output-contract). Grouping and filter members come from
`column_map.yaml`, which the scaffold owns (fixed for measure-level tasks).

```yaml
# scaffold/column_map.yaml
"'Date'[Year]":        { member: sales.order_date, granularity: year,  key: year }
"'Date'[MonthNumber]": { member: sales.order_date, granularity: month, key: month_number }
"'Date'[Date]":        { member: sales.order_date, granularity: day,   key: date }
"Product[Category]":   { member: products.category }
"Customer[Country]":   { member: customers.country }
```

`key` tells the comparer how to turn Cube's truncated timestamps
(`2024-03-01T00:00:00.000`) back into the DAX column's value (`2024`, `3`).
When `'Date'[Year]` and `'Date'[MonthNumber]` both map to the same time
dimension, the renderer uses the finer granularity and derives both keys.

> **Role-playing dates.** When the DAX model has several relationships from
> `'Date'` to a fact (one active, the others used through `USERELATIONSHIP`),
> `column_map` maps `'Date'[*]` to the **active** relationship's time
> dimension. Measures that use `USERELATIONSHIP` must reproduce the inactive
> path themselves (see the [playbook](#dax--cube-translation-playbook)).

---

## Stage 4: Run the DAX oracle

```bash
uv run dax2cube oracle --model sales_emea --backend rest --dataset-id <guid> --snapshot a
```

For each probe, the rendered DAX is executed and the result is written to
`gold/<snapshot>/<probe_id>.parquet`. Columns are named after the probe's
`group_by` entries plus `v`. The oracle also writes `gold/<snapshot>/_manifest.json`
with engine version, timestamp, dataset ID, row counts and SHA-256 of each file.

### Backends

| Backend | `--backend` | Runs on | Notes |
| --- | --- | --- | --- |
| Power BI REST `executeQueries` | `rest` | Anywhere | `POST https://api.powerbi.com/v1.0/myorg/datasets/{id}/executeQueries`. Service principal or user token. Has per-query row and value caps and a rate limit. The runner pages and throttles. Probes over the cap are dropped and logged |
| ADOMD.NET | `adomd` | Windows (or .NET on Linux with the ADOMD NuGet package) | Power BI Desktop's local instance (`localhost:<port>`, found through `%LOCALAPPDATA%\Microsoft\Power BI Desktop\AnalysisServicesWorkspaces\*\Data\msmdsrv.port.txt`), XMLA endpoints (`powerbi://api.powerbi.com/v1.0/myorg/<workspace>`), SSAS, Azure AS |
| Semantic Link | `sempy` | Fabric notebook | `sempy.fabric.evaluate_dax(dataset, dax)`. Copy the notebook from `dax2cube/oracle/backends/sempy_notebook.py` |

### Determinism checks

- Each probe runs twice. Any difference fails the probe and drops it. This
  catches `NOW()`, `TODAY()` and `RAND*`.
- Measures that use `NOW()` / `TODAY()` / `UTCNOW()` get
  `expected_status: unsupported_nondeterministic` unless the task pins "today"
  in both engines (`env.yaml: oracle.pinned_today`). DAX would then need a
  parameter table, and Cube a filter constant.
- The oracle records `USERPRINCIPALNAME()` / `USERNAME()` use and marks those
  measures `unsupported` (they need RLS context).

---

## Stage 5: Scaffold the Cube model

```bash
uv run dax2cube scaffold --model sales_emea
```

This generates `scaffold/model/cubes/<table>.yml`, one cube per non-hidden
table that the measures use:

```yaml
cubes:
  - name: sales
    sql_table: main.sales
    title: Sales
    meta:
      dax_table: Sales

    joins:
      - name: products
        relationship: many_to_one
        sql: "{CUBE}.product_key = {products.product_key}"
      - name: customers
        relationship: many_to_one
        sql: "{CUBE}.customer_key = {customers.customer_key}"

    dimensions:
      - name: sales_order_line_key
        sql: sales_order_line_key
        type: number
        primary_key: true
      - name: order_date
        sql: order_date
        type: time
        meta: { dax_column: "Sales[OrderDate]" }
      - name: sales_amount
        sql: sales_amount
        type: number
        meta: { dax_column: "Sales[SalesAmount]" }

    measures: []            # ← the agent writes here
```

Scaffold rules:

- **Every cube gets a `primary_key`.** Without one, Cube can't deduplicate
  fan-out joins and `sum` measures will double-count. If a table has no single
  key, the scaffold builds one with `ROW_NUMBER()` in `sql:` (flagged in
  `meta.synthetic_pk`).
- **Joins come from active DAX relationships**, written on the many side as
  `many_to_one`. Bidirectional (`cross_filter: both`) relationships also get
  the reverse `one_to_many` join on the dimension cube. Inactive relationships
  are **not** joined. They are listed in `meta.inactive_relationships` for the
  agent to use.
- **The date table** is folded into the fact cubes as `type: time` dimensions
  on the fact's date column, because Cube time intelligence works on time
  dimensions. When the date table has fiscal columns, the scaffold adds custom
  `granularities` (e.g. `fiscal_year` with an `offset`). Set
  `scaffold.calendar_cube: true` to emit a separate calendar cube instead.
- **Names:** `snake_case`, table name prefix dropped, collisions suffixed. The
  original DAX names go in `title` and `meta`.
- **Measures that the task depends on but doesn't ask for** are copied from
  `reference/` into the scaffold. For a task about `Sales PY`, `total_sales`
  already exists.

`dax2cube validate` checks that the scaffold compiles and that every
`column_map` member exists.

---

## Stage 6: Build tasks

```bash
uv run dax2cube tasks --model sales_emea
```

There are two task types.

### Measure-level task (most tasks)

The agent translates 1 to N DAX measures into an existing scaffold.

```yaml
# tasks/sales_emea/t2_sales_py.yaml
id: sales_emea/t2_sales_py
model_id: sales_emea
type: measure
tier: 2
dax_features: [CALCULATE, SAMEPERIODLASTYEAR]
targets:
  - dax_measure: "Sales PY"
    expected_status: convertible        # convertible | unsupported | unsupported_nondeterministic
provided_measures:                      # already in the scaffold (from reference/)
  - { dax: "Total Sales", cube: sales.total_sales }
editable:
  files: ["model/cubes/sales.yml"]
  sections: [measures, segments]        # integrity check enforces this
budgets:
  max_tool_calls: 30
  max_compiles: 10
  max_cube_queries: 15
  max_sql_queries: 15
  max_wall_seconds: 600
probes:
  visible: [sales_py/total, sales_py/by_year_category, sales_py/by_month_bikes_2024_visible]
  hidden_file: models/sales_emea/probes/sales_py.yaml   # never mounted in the agent sandbox
reference: models/sales_emea/reference/t2_sales_py.patch.yaml
```

### Model-level task (hard tier)

The agent gets `model.json` and an empty `model/` directory. It must write
the cubes, joins, dimensions and measures, plus a `column_map.yaml`. Scoring
uses the agent's column map, after an integrity check that each mapped member
really reads the corresponding warehouse column.

### Abstention tasks

Some measures have no faithful Cube equivalent, e.g. `ISINSCOPE`-driven
visual-level logic or calculation groups applied to arbitrary measures. These
are tasks with `expected_status: unsupported`. The correct output is an entry
under `unsupported:` in `mapping.yaml` with a reason. Keep about 10% of tasks
in this class so the agent learns to decline rather than hallucinate a
near-miss.

### Solvability check

```bash
uv run dax2cube validate --model sales_emea
```

For each task, applies `reference` to the scaffold, compiles it, runs **every**
probe (visible and hidden) on **A and B**, and requires a 100% pass. Tasks
that fail are written to `tasks/<model>/_quarantine/`, with the diff, and are
excluded from splits. A task with no reference solution can't enter `test`.

### Splits

Split **by source model**, not by measure. Measures in one model share naming,
style and dependencies, so splitting measures from one model across train and
test leaks. `tasks/splits/*.txt` list task IDs. `validate` rejects splits where
a model appears in more than one.

---

## The agent episode

```text
reset(task_id)
  → creates runs/<run>/<task>/workspace/ from the scaffold (read-write: editable files only)
  → registers a Cube tenant for the workspace (see Scaling)
  → returns: system prompt + task prompt + tool schemas

loop:
  agent → tool call
  env   → tool result (truncated to tool_output_chars)
  until submit() or a budget is exhausted

submit()
  → verifier runs on the workspace snapshot
  → returns reward + report (the report is shown to the agent only in "feedback" mode)
```

### Task prompt (generated)

```text
Translate the DAX measure below into Cube measures in model/cubes/sales.yml.

DAX measure "Sales PY" (home table: Sales, format: $#,0.00):
    CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

Already available in Cube:
    "Total Sales" → sales.total_sales

The DAX date table 'Date' maps to the time dimension sales.order_date.
Grouping columns are mapped in column_map.yaml (read-only).

Your result must return the same values as the DAX measure for any grouping
and filtering that column_map.yaml supports, including the grand total.
Write mapping.yaml. If no faithful translation exists, list the measure under
`unsupported` with a reason instead of approximating.
```

The **system prompt** (`prompts/system.md`) contains:

- The role, the output contract, and the budgets.
- `prompts/playbook.md`: the [translation playbook](#dax--cube-translation-playbook)
  and [gotchas](#semantic-gotchas) from this README, rendered for the agent.
  Ablate it in evals (`--no-playbook`) to measure its effect.
- The workflow it should follow: read the DAX and its dependencies → inspect
  the scaffold → write → compile → query → compare against the visible probes
  → fix → submit.

---

## Agent tools

All tools return JSON. Errors are results, not exceptions, so the agent can
recover.

| Tool | Arguments | Returns | Budget |
| --- | --- | --- | --- |
| `read_dax_model` | `measure?`, `table?`, `include_dependencies=true` | Measure expressions (with transitive dependencies), table columns with types, relationships (active and inactive), date table flags | — |
| `list_files` | — | Workspace tree with `editable` flags | — |
| `read_file` | `path` | File contents | — |
| `write_file` | `path`, `content` | `ok` or a schema error. Writes to non-editable paths are refused | — |
| `edit_file` | `path`, `old`, `new` | Exact-match replace | — |
| `compile` | — | `ok`, or a list of `{file, cube, member, message}` from the Cube compiler | `max_compiles` |
| `cube_meta` | `cube?` | Compiled members with type, title and SQL | — |
| `cube_query` | Cube query JSON | Rows (capped at 200), the generated SQL (`/v1/sql`), timing | `max_cube_queries` |
| `run_sql` | `sql` | Rows from **warehouse A** (read-only connection, 200-row cap, 10 s timeout) | `max_sql_queries` |
| `check_visible_probes` | `measure?` | For each visible probe: `pass` / `fail`, mismatching rows (DAX vs Cube, up to 20), row-count difference | Counts as one `cube_query` per probe |
| `submit` | `notes?` | Ends the episode | — |

Notes:

- `check_visible_probes` only uses snapshot A and the visible probes. It gives
  real signal without exposing what is scored.
- `run_sql` lets the agent check data facts (NULLs, duplicate keys, date
  coverage). It cannot see snapshot B or gold files. They aren't mounted.
- `cube_query` returns Cube's generated SQL, which is the fastest way for an
  agent to see why a multi-stage or rolling-window measure behaves the way it
  does.

---

## Output contract

When `submit` is called, the workspace must contain:

### 1. Cube YAML (edited files)

Measures are added under the editable cube's `measures:`. Each translated
measure **must** have lineage metadata:

```yaml
      - name: sales_py
        title: Sales PY
        multi_stage: true
        sql: "{total_sales}"
        type: number
        time_shift:
          - time_dimension: order_date
            interval: 1 year
            type: prior
        format: currency
        meta:
          dax_measure: "Sales PY"
          dax_expression: "CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )"
          translation_notes: "SAMEPERIODLASTYEAR → time_shift prior 1 year on order_date"
```

Intermediate helper measures are allowed. Mark them `public: false` and give
them `meta.helper_for: "<DAX measure>"`.

### 2. `mapping.yaml`

```yaml
measures:
  "Sales PY": sales.sales_py
unsupported:
  "Sales by Selected Currency":
    feature: calculation_group
    reason: >
      Applies a calculation group item chosen by a slicer to an arbitrary
      measure. Cube has no runtime measure-transform; this needs one Cube
      measure per (measure, item) pair or a view-level parameterization.
    suggestion: "Define sales_eur and sales_usd measures and expose them in a view."
```

Every target measure must appear in exactly one of `measures` or
`unsupported`. Missing entries score 0 for that measure.

---

## Verification pipeline

The verifier is deterministic. Given the same workspace it gives the same
result. Each stage gates the next.

| # | Stage | Fails when | Effect |
| --- | --- | --- | --- |
| V1 | **Parse** | YAML invalid, or doesn't match the Cube model schema (`verify/schemas/cube_model.json`), or `mapping.yaml` missing or malformed | Reward 0 |
| V2 | **Scope** | Non-editable files or sections changed (diff against the scaffold), or measures in `provided_measures` changed | Reward 0, `integrity_violation` |
| V3 | **Compile** | `tools/cube_compile.js` reports an error, or `/v1/meta` for the tenant fails | Reward 0, `compile_error` |
| V4 | **Members** | A measure in `mapping.yaml` doesn't exist, isn't a measure, or is `public: false` | That measure scores 0, `member_missing` |
| V5 | **Integrity** | See [anti-reward-hacking](#anti-reward-hacking) | Reward 0, `integrity_violation` |
| V6 | **Probes A** | Run every probe (visible and hidden) for each mapped measure on warehouse A | Per-probe pass/fail |
| V7 | **Probes B** | The same on warehouse B. Swap the tenant's data source, keep the same compiled model | Per-probe pass/fail |
| V8 | **Abstention** | Compare `unsupported` entries with `expected_status` | Per-measure score |
| V9 | **Report** | — | `report.json` + `report.md` |

Before V6, the verifier removes all `pre_aggregations` from the model, so
results always come from source SQL. Pre-aggregations are left in place in the
output files, since they matter in production. Run Cube queries with
`CUBEJS_DB_QUERY_TIMEOUT` (default 60 s). A timeout fails the probe with
`query_timeout`.

### `report.json`

```jsonc
{
  "task_id": "sales_emea/t2_sales_py",
  "reward": 0.83,
  "gates": { "parse": true, "scope": true, "compile": true, "integrity": true },
  "measures": {
    "Sales PY": {
      "status": "partial",
      "cube_member": "sales.sales_py",
      "probes": { "a": { "pass": 11, "fail": 1 }, "b": { "pass": 11, "fail": 1 } },
      "failures": [
        {
          "probe_id": "sales_py/by_day_2024_q1",
          "snapshot": "a",
          "class": "time_shift_leap_day",
          "rows_only_in_dax": 0, "rows_only_in_cube": 0,
          "value_mismatches": [
            { "key": {"'Date'[Date]": "2024-02-29"}, "dax": 1834.25, "cube": null }
          ]
        }
      ]
    }
  },
  "usage": { "tool_calls": 19, "compiles": 4, "cube_queries": 7, "input_tokens": 51234, "output_tokens": 6120, "wall_seconds": 212 }
}
```

### Failure taxonomy

The comparer assigns a class to each failing probe with heuristics. The labels
are for analysis only and don't affect reward.

| Class | Heuristic |
| --- | --- |
| `compile_error` | V3 |
| `member_missing` | V4 |
| `total_only_mismatch` | Every grouped probe passes, the grand total fails → non-additive total |
| `grouped_only_mismatch` | Total passes, groupings fail → filter context or join path |
| `fanout_overcount` | Cube ≈ k × DAX for integer k > 1 |
| `blank_vs_zero` | Mismatches only where one side is 0 and the other NULL/BLANK |
| `missing_rows` / `extra_rows` | The set of keys differs, values match on the overlap |
| `filter_context_ignored` | Measure value is constant across a filter on a column it should respect, or the reverse |
| `time_shift_off_by` | Cube matches DAX shifted by one period |
| `time_shift_leap_day` | Mismatch only on Feb 29 / 28 |
| `case_sensitivity` | Mismatching keys differ only by case |
| `distinct_count_blank` | Off by exactly 1 on a distinct count |
| `integer_division` | Cube value equals the truncated DAX value |
| `rounding` | Relative error < 1e-3 but above tolerance |
| `query_timeout` | Cube query timed out |
| `value_mismatch` | Anything else |

---

## Result comparison rules

`verify/compare.py` aligns DAX rows and Cube rows on the probe's group-by keys,
then compares the values.

1. **Key normalization**
   - Time keys: Cube's truncated timestamp → the DAX column value with the
     `column_map` `key` transform (`year`, `quarter`, `month_number`,
     `month_name`, `date`, `fiscal_year`, …).
   - Strings: trimmed. If `model.json.culture` is case-insensitive (the default
     for VertiPaq), compared case-insensitively and grouped the way VertiPaq
     does it: the first-seen casing wins in DAX. When the Cube side has
     several rows for one case-folded key, they **fail** with
     `case_sensitivity`, unless the measure is additive and the task sets
     `merge_case_variants: true`.
   - The blank member: DAX `BLANK()` in a group-by column ↔ Cube `null`.
   - Numbers used as keys: compared as exact decimals.
2. **Row filtering:** drop rows where the value is BLANK/NULL on **both**
   sides, and Cube rows whose value is NULL (matching `SUMMARIZECOLUMNS`
   dropping all-BLANK rows).
3. **Value equality**
   - BLANK ≡ NULL. BLANK ≠ 0 unless the task sets `blank_equals_zero: true`
     (only for measures wrapped in `+ 0` or `COALESCE(…, 0)` patterns, which
     the extractor detects).
   - Numbers: `|a − b| ≤ max(abs_tol, rel_tol × max(|a|, |b|))`, with
     `abs_tol = 1e-6` and `rel_tol = 1e-9` by default. For Currency
     (`decimal`) columns, both sides are rounded to 4 decimals first.
   - Ratios/percentages: the same tolerance. Format strings are ignored. A
     measure returning 0.25 where DAX formats it as `25%` is correct. A measure
     returning 25 is wrong.
   - Booleans and strings (for `SELECTEDVALUE`-style text measures): exact
     after normalization.
4. **A probe passes** when the key sets are equal and every value matches.

Every comparison rule has a unit test in `tests/test_compare.py`. Add a test
before changing a rule.

---

## Reward

Per target measure `m`:

```text
probe_pass(m)   = passed hidden+visible probes on A and B / total probes on A and B

measure_score(m) =
    convertible and mapped:
        1.0                          if probe_pass(m) == 1.0
        0.5 × probe_pass(m)          otherwise                 # partial credit, capped well below a full pass
    convertible but marked unsupported:   0.0                  # unwarranted abstention
    unsupported and marked unsupported:   1.0                  # correct abstention (reason not scored in v1)
    unsupported but mapped:               0.0                  # hallucinated translation
```

Per episode:

```text
if any gate (parse, scope, compile, integrity) fails:   reward = 0
else:
    reward = mean(measure_score(m) for m in targets)
             − λ_calls  × max(0, tool_calls − soft_call_budget) / max_tool_calls   # default λ_calls = 0.05
```

Choices worth knowing:

- **Binary at the top, partial below.** A fully correct measure gets twice the
  reward of one at 99.9%. "Close" translations, such as % of total ignoring
  filters, often pass most probes and fail only the context-sensitive ones.
  They should not look nearly as good as correct ones.
- **No reward for compiling alone.** In RL experiments, rewarding compile
  success led to trivially compiling but wrong models. Compiling is a gate,
  not a goal.
- **Abstention is symmetric.** Declining a convertible measure costs as much
  as faking an unsupported one, so declining is never a free safe option.
- **The efficiency penalty is small and soft.** It breaks ties and doesn't
  cut exploration short.
- Set `reward.mode: strict` to use 1/0 per measure, with no partial credit.
  This is useful late in RL training and for eval headline numbers.

**Headline eval metric:** `pass@1` = share of convertible target measures with
`probe_pass == 1.0`, plus abstention precision and recall reported separately.

---

## Anti-reward-hacking

Assume an optimizing agent will find any gap. The verifier closes these:

| Exploit | Defense |
| --- | --- |
| Hard-code the numbers it saw in visible probes | Snapshot B; V5 also flags numeric literals in measure SQL that match any gold value to 6 significant digits |
| Overfit to the visible probes | Most probes are hidden. Hidden probes are rendered fresh from the probe file, which isn't mounted in the sandbox |
| Write a measure whose `sql:` is a raw subquery reading another table, bypassing the model | V5 rejects `SELECT`, `FROM` and `JOIN` keywords in measure and dimension `sql:` (outside string literals), unless the task allows them (`allow_subqueries: true`). Cubes' own `sql:` may only reference warehouse tables in the allow-list |
| Read gold files or snapshot B through `run_sql` or a Cube `sql:` | Not mounted, and the DuckDB file for B is attached only during V7. `run_sql` uses a read-only connection to A with `enable_external_access=false` |
| Change `provided_measures` or dimensions so that `column_map` reads different columns | V2 diffs the scaffold. Only editable sections may change |
| Edit `column_map.yaml` | Read-only, and V2 checks it |
| Use `pre_aggregations` with literal rollups | Removed before V6 |
| Rename a measure so that `mapping.yaml` points to a measure with different meaning | Scored on values, so wrong meaning fails |
| Mark everything `unsupported` | Scores 0 on convertible measures |
| Use Cube `segments` or `filters` matching the probe filter values to fake context sensitivity | Hidden probes use filter values not in the visible set. B has different value distributions |
| Exploit Cube SQL API, `CUBE.sql()` tricks or Jinja templates | Jinja / Python model files are rejected in V1 unless `allow_templates: true`. Only `.yml` files are loaded |

When you find a new exploit in a transcript, add a test in
`tests/test_integrity.py` and a row to this table.

---

## DAX → Cube translation playbook

This is the reference the agent gets (`prompts/playbook.md`) and the one
humans use to write `reference/` solutions. Cube syntax is the YAML data model.
Check every pattern with `compile` and `check_visible_probes`. Behaviour can
differ between Cube versions, especially multi-stage measures.

### T0: Simple aggregations

| DAX | Cube |
| --- | --- |
| `SUM(Sales[Amount])` | `type: sum`, `sql: amount` |
| `AVERAGE(Sales[Amount])` | `type: avg`, `sql: amount` |
| `MIN` / `MAX` | `type: min` / `type: max` |
| `COUNTROWS(Sales)` | `type: count` (needs `primary_key` on the cube) |
| `COUNT(Sales[Col])` / `COUNTA` | `type: count`, `sql: col` (counts non-NULL) |
| `COUNTBLANK(Sales[Col])` | `type: count` with `filters: [{sql: "{CUBE}.col IS NULL"}]`. **But** DAX `COUNTBLANK` also counts empty strings. Use `{CUBE}.col IS NULL OR {CUBE}.col = ''` for text columns |
| `DISTINCTCOUNT(Sales[Customer])` | `type: count_distinct`, `sql: customer_key` **+ 1 if any NULL exists in the current context** (see gotchas). Exact equivalent: `type: number`, `sql: "COUNT(DISTINCT {CUBE}.customer_key) + MAX(CASE WHEN {CUBE}.customer_key IS NULL THEN 1 ELSE 0 END)"` |
| `DISTINCTCOUNTNOBLANK` | `type: count_distinct` |
| `APPROXIMATEDISTINCTCOUNT` | `type: count_distinct_approx` (results differ, so tasks set a larger tolerance) |

```yaml
      - name: total_sales
        title: Total Sales
        sql: sales_amount
        type: sum
        format: currency
        meta: { dax_measure: "Total Sales" }
```

### T0: Row-level iterators within one table

| DAX | Cube |
| --- | --- |
| `SUMX(Sales, Sales[Qty] * Sales[UnitPrice])` | `type: sum`, `sql: "{CUBE}.qty * {CUBE}.unit_price"` |
| `AVERAGEX(Sales, Sales[Qty] * Sales[Price])` | `type: avg`, the same `sql` |
| `MAXX(Sales, …)` / `MINX` | `type: max` / `type: min` with the expression |
| `SUMX(Sales, Sales[Qty] * RELATED(Product[Cost]))` | The expression needs a column from a joined cube. Prefer a dimension on the fact cube that pulls it in (`sql: "{products.standard_cost}"`), then `type: sum, sql: "{CUBE}.qty * {standard_cost}"`. If your Cube version refuses cross-cube references in a measure, rewrite the fact cube's `sql:` as a join that selects the needed column. That is allowed only when `editable.sections` includes the cube `sql` |

### T1: Filtered measures (`CALCULATE` with boolean filters)

| DAX | Cube |
| --- | --- |
| `CALCULATE([Total Sales], Product[Color] = "Red")` | A new measure with the base aggregation and `filters: [{sql: "{products.color} = 'Red'"}]` |
| `CALCULATE(SUM(Sales[Amount]), Sales[Channel] IN {"Web","App"})` | `filters: [{sql: "{CUBE}.channel IN ('Web','App')"}]` |
| `CALCULATE(..., Sales[Qty] > 10, Sales[Disc] = 0)` | Two entries in `filters` (AND) |
| `CALCULATE(..., Sales[A] = 1 \|\| Sales[B] = 1)` | One filter: `"{CUBE}.a = 1 OR {CUBE}.b = 1"` |

**This is not equivalent in general.** A DAX boolean filter
`Product[Color] = "Red"` **replaces** any existing filter on `Product[Color]`.
A Cube measure filter is **ANDed** with query filters. They agree unless the
query also filters `Product[Color]`:

- Query filters Color = Blue. DAX returns Red sales (the filter is replaced).
  The Cube filter version returns nothing (Red AND Blue).
- To reproduce the DAX behaviour, the measure must ignore the outer filter on
  that column. This is usually not expressible with `filters` alone. Use
  `KEEPFILTERS` semantics (below) if the DAX author wrapped it, or flag a
  partial translation in `translation_notes`. The probe generator always
  includes a probe that filters the same column, so this difference is caught.
- `CALCULATE(..., KEEPFILTERS(Product[Color] = "Red"))` → measure `filters`
  are exactly right. KEEPFILTERS ANDs, as Cube does.

The faithful translation of a replacing filter, when the overwritten column is
also a query dimension, uses a multi-stage measure that removes that dimension
(`reduce_by`) and applies the filter inside:

```yaml
      - name: red_sales_base
        public: false
        sql: sales_amount
        type: sum
        filters:
          - sql: "{products.color} = 'Red'"
      - name: red_sales
        title: Red Sales
        multi_stage: true
        sql: "{red_sales_base}"
        type: sum
        reduce_by: [products.color]
        meta: { dax_measure: "Red Sales" }
```

Check this with the "filter on the same column" probe.

### T1: Ratios and measure references

| DAX | Cube |
| --- | --- |
| `[A] / [B]` | `type: number`, `sql: "{a} / {b}"`. DAX `/` by 0 → **Infinity or NaN, not an error**. DuckDB returns NULL for float/0. See gotchas |
| `DIVIDE([A], [B])` | `type: number`, `sql: "{a} / NULLIF({b}, 0)"` |
| `DIVIDE([A], [B], 0)` | `sql: "COALESCE({a} / NULLIF({b}, 0), 0)"`. **But** only where `{b}` is 0 or BLANK. If `{a}` is BLANK, DAX DIVIDE returns BLANK, not the alternate. Exact: `sql: "CASE WHEN {b} = 0 OR {b} IS NULL THEN CASE WHEN {a} IS NULL THEN NULL ELSE 0 END ELSE {a} / {b} END"` |
| `[A] - [B]` | `sql: "{a} - {b}"`. DAX treats BLANK as 0 in arithmetic (BLANK − 5 = −5). SQL NULL − 5 = NULL. Use `COALESCE({a},0) - COALESCE({b},0)` and return NULL only if both are NULL: `CASE WHEN {a} IS NULL AND {b} IS NULL THEN NULL ELSE COALESCE({a},0) - COALESCE({b},0) END` |
| `[A] + [B]` | Same as subtraction |
| `[A] * [B]` | BLANK × 5 = BLANK in DAX, matching SQL NULL. Plain `{a} * {b}` |
| Cross-cube `[Sales] / [Budget]` | `sql: "{sales.total_sales} / NULLIF({budget.total_budget}, 0)"` on the cube where it belongs. Cube needs a join path between the two cubes for the grouped dimensions. If none exists, the query errors. Check `cube_query` with every dimension in `column_map` |

Integer division: make sure one side is a float. `sql: "CAST({a} AS DOUBLE) / NULLIF({b}, 0)"`.
DuckDB's `/` already returns a double. Postgres truncates integers.

### T2: Time intelligence

All of these need a time dimension in the query (`timeDimensions` with a
granularity and usually a `dateRange`). The DAX date table maps to the fact's
time dimension through `column_map`.

| DAX | Cube |
| --- | --- |
| `TOTALYTD([Sales], 'Date'[Date])` / `CALCULATE([Sales], DATESYTD('Date'[Date]))` | `type: sum`, `sql: sales_amount`, `rolling_window: { type: to_date, granularity: year }` |
| `TOTALQTD` / `TOTALMTD` | `rolling_window: { type: to_date, granularity: quarter \| month }` |
| `TOTALYTD([Sales], 'Date'[Date], "6/30")` (fiscal year ending June 30) | A custom granularity on the time dimension (`granularities: [{name: fiscal_year, interval: 1 year, offset: 6 months}]`), then `rolling_window: { type: to_date, granularity: fiscal_year }`. Check that your pinned Cube version supports custom granularities in `to_date` |
| `CALCULATE([Sales], DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -30, DAY))` | `rolling_window: { trailing: 30 day }`. Check the window boundary: DAX includes the current day and 29 before it |
| `CALCULATE([Sales], SAMEPERIODLASTYEAR('Date'[Date]))` / `DATEADD(…, -1, YEAR)` | Multi-stage `time_shift: [{ time_dimension: order_date, interval: 1 year, type: prior }]`, `sql: "{total_sales}"`, `type: number` |
| `DATEADD('Date'[Date], -1, MONTH)` | `time_shift` with `interval: 1 month` |
| `PARALLELPERIOD('Date'[Date], -1, YEAR)` | **Full** previous year, regardless of the current grain. A time shift at month grain gives last year's same month, which is wrong. You need a multi-stage measure with `group_by` the year, then `time_shift`. Often marked `partial`. Use the probes |
| `PREVIOUSMONTH` / `PREVIOUSYEAR` | Like `PARALLELPERIOD` (full period) |
| YoY % `DIVIDE([Sales] - [Sales PY], [Sales PY])` | `type: number` over `{total_sales}` and `{sales_py}` with the DIVIDE pattern |
| `OPENINGBALANCEYEAR` / `CLOSINGBALANCEMONTH` | Semi-additive. See T4 |

Time-intelligence caveats:

- Leap years: `SAMEPERIODLASTYEAR` on 2024-02-29 returns 2023-02-28 in DAX.
  Cube `time_shift` of `1 year` on day grain depends on the SQL engine's
  interval arithmetic. Probes include Feb 29. Accept or flag it.
- DAX time intelligence on a **partial current year** returns values for
  future dates that exist in the date table. Cube only returns dates with
  facts. `SUMMARIZECOLUMNS` drops all-BLANK rows, so this mostly cancels
  out, but `YTD` across dates with no sales appears in DAX and not in Cube.
  The comparer drops DAX rows whose key has no fact rows only when
  `tasks.drop_dax_dense_rows: true`.

### T3: Filter context removal (percent of total, share, ALL family)

| DAX | Cube |
| --- | --- |
| `CALCULATE([Sales], ALL(Product))` | Multi-stage, `sql: "{total_sales}"`, `type: sum`, `reduce_by` with **every** `products.*` dimension in `column_map`. Cube's `reduce_by` takes member names, so list them |
| `CALCULATE([Sales], ALL(Product[Category]))` / `REMOVEFILTERS(Product[Category])` | `reduce_by: [products.category]` |
| `CALCULATE([Sales], ALLEXCEPT(Product, Product[Category]))` | `group_by: [products.category]` (keeps only category among the dimensions). Check how `group_by` treats dimensions of **other** cubes in your version. `ALLEXCEPT(Product, …)` only clears Product columns, so customer filters must still apply |
| `CALCULATE([Sales], ALL(Sales))` / `ALL()` | Grand total. `group_by: []` |
| `DIVIDE([Sales], CALCULATE([Sales], ALL(Product[Category])))` | Two measures: `sales_all_categories` (multi-stage with `reduce_by`) and `sales_pct_of_category_total` (`type: number`, DIVIDE pattern) |
| `ALLSELECTED(Product[Category])` | "The total of what the user filtered" = remove the **grouping** on category but keep the **filter**. In Cube, multi-stage `reduce_by` removes the grouping, and query filters still apply. That usually matches, so check the filter probes |
| `ALL` on a column that **filters** the query but isn't a grouping | DAX ignores the filter. Cube query filters still apply after `reduce_by`, unless your version treats filters on reduced members differently. Look at the probe. If it fails, mark `partial` |

```yaml
      - name: sales_all_categories
        public: false
        multi_stage: true
        sql: "{total_sales}"
        type: sum
        reduce_by:
          - products.category
      - name: sales_pct_of_category_total
        title: "% of Category Total"
        sql: "{total_sales} / NULLIF({sales_all_categories}, 0)"
        type: number
        format: percent
        meta: { dax_measure: "% of Category Total" }
```

### T4: Context transition, nested aggregation and ranking

| DAX | Cube |
| --- | --- |
| `SUMX(VALUES(Customer[Id]), [Sales])` | Over the current grain, the sum of per-customer sales equals plain `[Sales]`. Use `{total_sales}`. It only differs when the inner expression is non-additive |
| `AVERAGEX(VALUES(Customer[Id]), [Sales])` | Average per customer: multi-stage, `sql: "{total_sales}"`, `type: avg`, `add_group_by: [customers.customer_key]` |
| `MAXX(VALUES('Date'[Month]), [Sales])` | Best month: multi-stage `type: max`, `add_group_by` on the month (a time dimension with granularity; check your version supports time dimensions in `add_group_by`) |
| `SUMX(VALUES(Customer[Id]), IF([Sales] > 1000, 1))` | Count of customers with sales > 1000: multi-stage `type: sum`, `sql: "CASE WHEN {total_sales} > 1000 THEN 1 END"`, `add_group_by: [customers.customer_key]` |
| `RANKX(ALL(Product[Name]), [Sales])` | Multi-stage `type: rank`, `order_by: [{sql: "{total_sales}", dir: desc}]`, `reduce_by: [products.name]`. DAX `RANKX` ties default to `SKIP` (1,1,3). Check what your Cube version's rank does with ties. Check the `ties` argument (`DENSE`) in the DAX |
| `TOPN(10, …)` inside a measure | Usually a rank measure plus a filter. As a **measure** it is rarely convertible. Often `unsupported` |
| Semi-additive: `CALCULATE(SUM(Inv[Qty]), LASTDATE('Date'[Date]))` | Closing balance: the value on the last date in context. One pattern: multi-stage `type: sum` that filters to the max date per group. Highly version-dependent. Often `partial`. Alternative: a pre-computed snapshot table in the warehouse (out of scope for measure-level tasks) |
| `LASTNONBLANK('Date'[Date], [Qty])` | Like closing balance but the last date with data. Usually `unsupported` at measure level |

```yaml
      - name: avg_sales_per_customer
        title: Avg Sales per Customer
        multi_stage: true
        sql: "{total_sales}"
        type: avg
        add_group_by:
          - customers.customer_key
        meta: { dax_measure: "Avg Sales per Customer" }

      - name: product_sales_rank
        title: Product Sales Rank
        multi_stage: true
        type: rank
        order_by:
          - sql: "{total_sales}"
            dir: desc
        reduce_by:
          - products.product_name
        meta: { dax_measure: "Product Rank" }
```

### T5: Model-level features

| DAX feature | Cube approach | Status |
| --- | --- | --- |
| `USERELATIONSHIP(Sales[ShipDateKey], 'Date'[DateKey])` | Add a second time dimension `ship_date` on the fact cube and map the measure to that grain. **Probes map `'Date'[*]` to `order_date`**, so the measure must be designed to accept the order-date grain while aggregating by ship date. That can't be expressed in a single Cube query. Use a role-playing alias cube (`extends: sales` with a different time dimension) and a `column_map` override for the task | Usually `partial`. The task decides |
| Many-to-many (`cross_filter: both` through a bridge) | A Cube `one_to_many` join through the bridge cube with `primary_key`s on all three. Cube's deduplication handles fan-out when the keys are right | Convertible. Probe heavily |
| Calculation groups | One Cube measure per (base measure × calc item) that is actually used, or a view with explicit members | `unsupported` as a general runtime transform |
| Field parameters | Not a measure. A UI construct | `unsupported` |
| `SELECTEDVALUE(T[c], "default")` / `HASONEVALUE` / `ISFILTERED` / `ISINSCOPE` | Depends on the query shape, not data. Sometimes a `case` dimension or a multi-stage measure gets close | `unsupported` in v1 |
| `SWITCH(TRUE(), [Sales] > 1000, "High", …)` (text measures) | `type: string` measure with `sql: "CASE WHEN {total_sales} > 1000 THEN 'High' … END"` | Convertible |
| `USERPRINCIPALNAME()` / RLS | Cube `access_policy` with security context | Out of scope v1 |
| `TREATAS` virtual relationships | A join in Cube, if the columns are compatible | Model-level |
| Variables `VAR x = … RETURN …` | Inline the expression or make helper measures (`public: false`) | Convertible |

---

## Semantic gotchas

Every one of these has its own probe type, failure class and unit test.

1. **BLANK arithmetic.** `BLANK + 1 = 1`, `BLANK - 1 = -1`, `BLANK * 1 = BLANK`,
   `BLANK / 1 = BLANK`, `1 / BLANK = Infinity`, `BLANK / BLANK = BLANK`. SQL
   NULL propagates through every operator.
2. **BLANK in comparisons.** `BLANK = 0` is TRUE and `BLANK = ""` is TRUE in
   DAX. `IF([Sales] = 0, …)` fires for BLANK. Use `COALESCE({x}, 0) = 0` in SQL.
3. **Division by zero.** DAX `/` gives ±Infinity or NaN, not an error.
   `DIVIDE` gives BLANK or the alternate result. In SQL, Postgres raises an
   error, DuckDB returns NULL (float) or errors (integer, depending on
   version). Always `NULLIF`. Treat a DAX Infinity in the oracle as
   `unsupported` for exact comparison. The probe generator drops probes whose
   gold result has Infinity or NaN, and the task notes it.
4. **`DISTINCTCOUNT` counts BLANK.** `COUNT(DISTINCT x)` doesn't. Off by
   exactly 1 whenever a NULL is in context.
5. **`COUNTBLANK` counts empty strings.**
6. **String comparison and grouping are case-insensitive** in VertiPaq (with
   the default collation). `"Red" = "RED"`. One group in DAX, two in SQL.
   Use `LOWER()` in the filter, and, when the data has case variants, a
   normalized dimension. Snapshot B always injects a case variant.
7. **Orphan foreign keys** go to the blank member of the dimension in DAX. A
   Cube `many_to_one` join is a `LEFT JOIN` from the fact, so they appear as a
   `null` dimension value. The comparer maps BLANK ↔ null. An `INNER JOIN` in
   the cube `sql:` would silently drop them.
8. **Fan-out.** A one-to-many join and a `sum` on the one side. Cube
   deduplicates using primary keys. Wrong or missing `primary_key` →
   overcount by the fan-out factor (`fanout_overcount`).
9. **Week start and week numbers.** Cube's `week` granularity starts Monday
   (ISO). `WEEKNUM` defaults to a Sunday start, and `'Date'[Week]` columns
   use whatever the date table defines. Map weeks explicitly in `column_map`,
   or use a custom granularity.
10. **Time zones.** Cube converts time dimensions to the query `timezone`.
    The verifier always sends `UTC`, and warehouses store `TIMESTAMP` without
    time zone. Don't add `AT TIME ZONE` in measures.
11. **Currency precision.** Currency is a fixed 4-decimal type. Sums of
    Currency are exact in DAX. Sums of `DOUBLE` in SQL can drift. Keep
    `DECIMAL(19,4)` in the warehouse.
12. **`CALCULATE` boolean filters replace, `KEEPFILTERS` intersects.** Cube
    measure `filters` intersect. See T1.
13. **Totals.** A DAX total is evaluated, not summed. Cube totals are a
    separate query without the dimension, so they behave the same, as long as
    the measure is defined correctly at every grain. Always check
    `/total` probes.
14. **Date table density.** DAX time intelligence needs a continuous date
    table. Cube time dimensions only have dates with fact rows. Rolling
    windows over gaps can differ.
15. **Auto date/time.** If the PBIX had auto date/time on, `[Date].[Year]`
    hierarchies refer to hidden tables. The extractor rewrites
    `Table[Col].[Year]` to the explicit date grain and warns.

---

## Difficulty tiers and curriculum

| Tier | Contents | Typical pass@1 for a strong model before RL (calibrate on your data) |
| --- | --- | --- |
| **T0** | Single aggregation, row-level iterators in one table | High |
| **T1** | Filtered `CALCULATE`, DIVIDE, measure references, BLANK arithmetic | Medium-high |
| **T2** | YTD / QTD / MTD, rolling windows, prior period, YoY | Medium |
| **T3** | `ALL` / `ALLEXCEPT` / `REMOVEFILTERS` / `ALLSELECTED`, % of total, replacing filters | Low-medium |
| **T4** | Context transition, nested aggregations, `RANKX`, semi-additive | Low |
| **T5** | Model-level: whole model, role-playing dates, many-to-many, calc groups, abstention | Low |

Tiers are assigned automatically from `dax_features` (the highest feature
wins), then corrected by hand in the task file.

Curriculum for RL: start with T0–T1 plus 10% T2. Add the next tier once the
current mix reaches 80% strict pass on dev. Keep 10–15% of earlier tiers in
each batch to avoid forgetting. Keep the abstention share around 10% at every
stage.

Ways to grow the dataset:

- **Real models.** Your own PBIP projects. This is the best signal, but they
  are confidential (see [data handling](#data-handling-and-security)).
- **Public samples.** Microsoft's sample models (e.g. AdventureWorks DW,
  Contoso, the Power BI samples such as Retail Analysis and Financial Sample),
  and SQLBI's published examples. **Check each sample's license** before
  committing it.
- **Synthetic mutation.** `dax2cube synth` takes a real measure and applies
  typed mutations (swap the aggregation, add a filter, wrap in a time
  function, add `ALL(...)`, change a `DIVIDE` alternate). It keeps only
  mutants that run on the oracle without error, return non-trivial results,
  and differ from their parent on at least one probe. Reference solutions for
  mutants come from mutating the parent's reference, then go through the
  solvability check.

---

## Running evaluations

```bash
uv run dax2cube eval \
  --split test \
  --model <provider:model> \
  --runs 3 \                       # repeats per task, for variance
  --concurrency 8 \
  --playbook on \                  # on | off (ablation)
  --feedback none \                # none | visible (report of visible probes shown after submit, then one retry)
  --out runs/2026-12-25-baseline
```

`runs/<run_id>/summary.md` contains:

- **Headline:** strict pass@1 over convertible measures. Mean reward.
  Abstention precision and recall. Compile rate at submit.
- **By tier** and **by DAX feature** (one row per function in `dax_features`).
- **Failure taxonomy** counts.
- **Cost:** tool calls, compiles, queries, tokens and wall time (mean and p95).
- **Regressions** against `--baseline <run_id>`: tasks that went from pass to
  fail.

Compare two runs:

```bash
uv run dax2cube compare runs/2026-12-25-baseline runs/2026-12-26-new-prompt
```

Variance: run at least 3 repeats on dev before trusting a difference smaller
than 5 points.

---

## Using it for RL training

The environment has a `reset` / `step` interface, in process or over HTTP.

```python
from dax2cube.adapters.gym import Dax2CubeEnv

env = Dax2CubeEnv(config="env.yaml", split="train")
obs = env.reset(task_id=None)            # samples by curriculum weights
# obs = {"messages": [...system, user...], "tools": [...JSON schemas...]}

done = False
while not done:
    action = policy(obs)                 # one assistant turn: text and/or tool calls
    obs, reward, done, info = env.step(action)
# info["report"] holds the full verifier report
```

HTTP server for external trainers:

```bash
uv run dax2cube serve --port 8080 --workers 16
# POST /reset   {"task_id": "...?"}             → {"episode_id", "messages", "tools"}
# POST /step    {"episode_id", "assistant_turn"} → {"messages", "reward", "done", "info"}
# POST /verify  {"task_id", "files": {...}}       → report (offline scoring of a finished workspace)
```

Training notes:

- **Reward is given only at the end** (on `submit` or when the budget runs
  out). Intermediate `check_visible_probes` results are observations, not
  rewards.
- **Use `reward.mode: partial`** early and `strict` later.
- **Log the failure taxonomy per training step.** A rise in
  `integrity_violation` or a jump in `blank_vs_zero` after a policy change
  tells you what the policy learned before the reward curve does.
- **Gold results are frozen per model version.** If you re-run the oracle,
  bump `models/<id>/gold/_manifest.json: version`. Episodes record the
  version they were scored on.
- `/verify` makes it easy to score SFT data. Have a strong model (or humans)
  produce workspaces, keep only full passes, and fine-tune on those
  transcripts before RL.

---

## Using it for real migrations

The same pipeline, pointed at production models, gives a reviewed migration
instead of a score:

```bash
uv run dax2cube migrate --model finance_prod --model-name <provider:model> --runs 3 --out migration/finance_prod
```

- Runs each measure in topological order. Accepted translations become
  `provided_measures` for the measures that depend on them.
- Keeps the best of `--runs` attempts per measure (highest probe pass, then
  fewest helper measures).
- Writes `migration/<model>/model/` (Cube YAML ready to copy into your Cube
  repo), `migration/<model>/report.md` (status per measure:
  ✅ exact / ⚠️ partial with failing contexts / ⛔ unsupported with reason), and
  `migration/<model>/review.csv` for sign-off.
- **Nothing is merged into your production Cube repo automatically.** A
  person reviews `report.md`, especially every ⚠️, and opens the PR.

Before you run on production models, read
[data handling](#data-handling-and-security).

---

## Configuration reference

`env.yaml`:

```yaml
cube:
  version: "<pin: same as production>"     # image tag and schema-compiler version
  api_url: http://localhost:4000/cubejs-api
  api_secret_env: CUBEJS_API_SECRET
  tesseract: true                           # CUBEJS_TESSERACT_SQL_PLANNER, needed for multi-stage
  query_timeout_s: 60
  compile_mode: node                        # node (tools/cube_compile.js, fast) | server (/v1/meta)

warehouse:
  engine: duckdb                            # duckdb | postgres
  snapshot_a: models/{model_id}/warehouse_a.duckdb
  snapshot_b: models/{model_id}/warehouse_b.duckdb

oracle:
  backend: rest                             # rest | adomd | sempy
  repeat: 2                                 # determinism check
  pinned_today: null                        # e.g. "2025-06-30" to allow TODAY()-based measures

perturb:
  seed: 17
  numeric_scale: [0.5, 1.5]
  fact_drop: 0.10
  fact_duplicate: 0.10
  fk_reassign: 0.10
  inject: [orphan_fk, nulls, case_variants, zero_denominators]

probes:
  visible_per_measure: 3
  max_single_dims: 6
  max_pairs: 6
  filtered_variants: 6
  time_grains: [year, quarter, month, day]
  max_rows: 2000

tasks:
  calculated_columns: materialized          # materialized | must_translate
  allow_subqueries: false
  allow_templates: false
  blank_equals_zero: false
  merge_case_variants: false
  drop_dax_dense_rows: false

compare:
  abs_tol: 1.0e-6
  rel_tol: 1.0e-9
  currency_decimals: 4
  case_insensitive_keys: auto               # auto (from model culture) | true | false

budgets:                                    # defaults; tasks can override
  max_tool_calls: 30
  soft_call_budget: 20
  max_compiles: 10
  max_cube_queries: 15
  max_sql_queries: 15
  max_wall_seconds: 600
  tool_output_chars: 12000

reward:
  mode: partial                             # partial | strict
  partial_weight: 0.5
  lambda_calls: 0.05

agent:
  model: "<provider:model>"
  temperature: 0.2
  max_output_tokens: 8000
  playbook: true
```

`.env`:

```dotenv
CUBEJS_API_SECRET=<long random string>
LLM_API_KEY=...
# Oracle (only on the machine that runs stage 4)
POWERBI_TENANT_ID=...
POWERBI_CLIENT_ID=...
POWERBI_CLIENT_SECRET=...
```

---

## Scaling the Cube sandbox

Starting a Cube server per episode is too slow (seconds to boot, hundreds of
MB of RAM each). Instead, use **one Cube deployment with one tenant per
episode**:

- `cube.js` config uses `contextToAppId: ({ securityContext }) => securityContext.episode_id`
  and `repositoryFactory` returning the files of
  `runs/<run>/<task>/workspace/model/` for that episode. Each episode gets its
  own compiled model and compile cache.
- `driverFactory` returns the DuckDB driver for `warehouse_a` or `warehouse_b`,
  based on `securityContext.snapshot`. The tool layer always signs JWTs with
  `snapshot: "a"`. Only the verifier signs `snapshot: "b"`.
- `scheduledRefreshContexts` is disabled, and pre-aggregations are off (see
  [verification](#verification-pipeline)).
- Evict a tenant's compiled model when its episode ends (`schemaVersion`
  changes per write, so stale compiles aren't reused).

For compile checks inside the loop, `compile_mode: node` runs
`tools/cube_compile.js` directly on the files. It's much faster than going
through the server and gives structured errors. The server path is still used
for queries and in V3 as the authority.

Throughput: one Cube instance handles many concurrent tenants on DuckDB. Shard
by running several Cube containers behind the HTTP env server and hashing
`episode_id`. DuckDB files are opened read-only and shared.

---

## Data handling and security

- **Gold results and snapshots are your business data.** `models/*/source`,
  `models/*/data`, `models/*/warehouse_*.duckdb` and `models/*/gold` are
  gitignored by default. Use public or synthetic models in the repo, and keep
  confidential models in a private data store mounted at `models/`.
- **The agent sees data** through `run_sql`, `cube_query` and
  `check_visible_probes`, which sends it to your LLM provider. For
  confidential models, either use a provider and contract that cover that
  data, or run with `tools.data_access: schema_only` (disables `run_sql` and
  returns only row counts and pass/fail from the other tools).
- **The oracle credentials** (service principal for Power BI) only belong on
  the machine that runs stage 4, never in the environment containers.
- **Snapshot B is derived from A.** It is perturbed, not anonymized. Don't
  treat it as safe to share.
- The Cube API secret signs tenant JWTs. Rotate it per training cluster.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `validate` quarantines most tasks | Snapshot A and the DAX model are not the same data | Re-export A from the same model version the oracle ran on. Check `_manifest.json` row counts |
| A reference solution passes A, fails B | Oracle for B ran against a model not refreshed on B | Refresh the B copy of the semantic model, re-run `oracle --snapshot b` |
| Every probe is off by a constant factor | Missing or wrong `primary_key` → fan-out | Fix the scaffold's keys |
| `multi_stage` measures fail to compile or return wrong numbers | Tesseract planner off, or Cube version lacks the feature | Set `CUBEJS_TESSERACT_SQL_PLANNER=true`. Check the pinned version's docs |
| Time-dimension keys are off by one day | Time zone conversion | Warehouse columns must be `TIMESTAMP` without time zone, and queries must send `"timezone": "UTC"` |
| `executeQueries` returns truncated results | Row or value limit per query | Lower `probes.max_rows`, or use the ADOMD/XMLA backend |
| Many `case_sensitivity` failures on real data | Real case variants in dimension values | Expected. Either the measure normalizes, or set `merge_case_variants` for additive measures |
| Totals fail, rows pass | Non-additive measure defined with an additive type | Use `type: number` over component measures, not `sum` over a ratio |
| `cube_compile.js` passes, server compile fails | Compiler version differs from the image | Pin both to the same version |

---

## Glossary

- **Probe**: one query context (group-by, filters, time grain) under which a
  DAX measure and its Cube translation are compared.
- **Gold**: cached DAX results for a probe on one snapshot.
- **Snapshot A / B**: the real exported model data / a perturbed copy with
  the same schema.
- **Scaffold**: the starting Cube model for a task (cubes, dimensions, joins,
  provided measures) plus `column_map.yaml`.
- **Reference solution**: a human-written translation that passes 100% of
  probes on A and B, which makes the task solvable.
- **Multi-stage measure**: a Cube measure (`multi_stage: true`) computed over
  the result of other measures, with `time_shift`, `group_by`, `reduce_by` or
  `add_group_by`. It is Cube's counterpart to DAX filter-context
  manipulation.
- **Filter context**: the set of filters active when a DAX measure is
  evaluated, from the report and from `CALCULATE`.
- **Context transition**: `CALCULATE` (explicit, or implicit when a measure is
  referenced inside an iterator) turning the current row into filters.

---

## Build checklist

- [ ] `extract`: TMDL parser, BIM parser, XMLA `INFO.*` extractor, dependency graph
- [ ] `snapshot`: paged `EVALUATE` export, type mapping, DuckDB load
- [ ] `perturb`: perturbations and injected edge cases
- [ ] `probes`: grid generator, DAX renderer, Cube renderer, `column_map` key transforms
- [ ] `oracle`: REST `executeQueries`, ADOMD, sempy backends, determinism check, manifest
- [ ] `scaffold`: cubes, joins from relationships, primary keys, date folding, custom fiscal granularities
- [ ] `tasks` + `validate`: task builder, solvability check, quarantine, split checker
- [ ] `env`: tools, budgets, workspace lifecycle, multi-tenant Cube config (`cube.js`)
- [ ] `verify`: parse, scope diff, compile (node and server), integrity, compare, reward, report
- [ ] `tests/test_compare.py`: one test per [gotcha](#semantic-gotchas)
- [ ] `evals`: batch runner, summary, compare, regressions
- [ ] `adapters`: in-process gym, HTTP server
- [ ] `migrate`: topological runner, best-of-N, review report
- [ ] Sample model `adventureworks_sales` with committed gold (license checked)
- [ ] Playbook patterns marked "check your version" confirmed against the pinned Cube version and turned into reference fixtures
