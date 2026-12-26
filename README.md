# NZ Port Container Handling Dashboard (Power BI, FIGS data)

A single-page Power BI dashboard over Ministry of Transport **FIGS** (Freight
Information Gathering System) **quarterly** port container-handling data for
six NZ ports. This is historical quarterly reporting - not real-time
operations software, and not an enterprise system.

> **How this was built:** with AI assistance (Gemini), then audited line by line against the code and data. Claims below describe what the current code actually does, including its limitations.

## Data

- Source: Ministry of Transport FIGS port container handling series, exported
  to `FIGS port container handling.csv`. The extract date and source URL were
  not recorded in the repo - a documentation gap to fix on the next refresh.
- **421 rows**, 6 ports (Auckland, Tauranga, Napier, Lyttelton, Wellington,
  Otago), **71 quarters, 2009 Q1 to 2026 Q3**. Auckland has 66 rows (five
  quarters missing); the other ports have 71 each. 3 rows have all measures
  blank. The unnamed spreadsheet index column has been removed from the CSV.
- Measures: `Containers` (quarterly throughput), `Crane Rate` (lifts per crane
  per working hour), `Ship Rate` (containers per hour a ship is at berth;
  higher than crane rate because several cranes work one ship), and
  `Vessel Rate` (in the source data but not used in the report).

## Model and measures

Star schema as built in the PBIX: `Fact_Port_Operations` at port-quarter
grain, `Dim_Port` (with North/South Island attribute, single-direction
filtering) and a generated continuous `Dim_Date` calendar. Quarter text such
as `2026 Q3` was parsed to a quarter-start date in Power Query to join the
date dimension. The Power Query (M) code and exact DAX inside the PBIX are
not committed as text in this repo; `docs/corrected-measures.dax` is the
paste-in correction file and should become the source of truth.

A Tabular Editor **calculation group** ("Time Intelligence") evaluates any
base measure as Current / SPLY (same period last year) / YoY % / YTD via
`SELECTEDMEASURE()`, avoiding 3 measures x 4 time views = 12 measures.
Island bookmark buttons (Reset / North Island / South Island) and tooltip
pages (port health status, average ship rate by port) are included.

## Known flaws - read before quoting numbers

1. **"Current" currently means all of history.** With no date filter
   selected, Current Total Containers for Tauranga is 11,389,297 (sum
   2009-2026), SPLY is that cumulative sum shifted one year, and "YoY %"
   (about 7% for Tauranga; network card 4.80%) is cumulative-history growth,
   not year-on-year growth of a defined period. Fix in Power BI Desktop: set
   a default date filter (latest quarter or rolling 4 quarters). The PBIX
   binary has not been edited.
2. **YoY % formatting bug:** Total Containers YoY shows 0.07/0.06/0.10 instead
   of 7%/6%/10% in the matrix; the calculation group's dynamic format string
   is not applying to that measure. Corrected format string in
   `docs/corrected-measures.dax`.
3. **Crane/ship rates are unweighted averages** of quarterly rates: a quiet
   quarter counts the same as a peak quarter. Weighted versions
   (containers / implied crane-hours) are in `docs/corrected-measures.dax`.
4. **Port Health Status thresholds (crane rate < 25 bottleneck, < 30
   moderate) are illustrative cut-offs chosen from the data spread**, not
   FIGS or port-industry standards.
5. The trend line chart is titled "Quarterly Container Throughput by Port"
   but plots a single annual series; the tooltip ship-rate values do not
   reconcile with the matrix values; three centre panels are unfinished
   layout leftovers; one tooltip card truncates its text; matrix numbers use
   Indian digit grouping (locale) instead of en-NZ. All are Desktop fixes,
   listed in `docs/corrected-measures.dax`.

## Supported insight

Throughput is concentrated: over the full history Tauranga handles 37.22%
and Auckland 28.11% of containers (about 65% combined; all-history total
30.60M). Earlier README claims about seasonal crane-rate alerts and South
Island volatility were not supported by any analysis in the repo and have
been removed.

## Repository structure

```text
FIGS port container handling.csv
Port Operations.pbix
docs/corrected-measures.dax
screenshots/
README.md
```

## Author

Satnam Singh - economist and data analyst. Incoming Master of Arts in
Economics candidate, Massey University (Auckland/Albany), starting February
2027. GitHub: [@Satnam-Singh-Analyst](https://github.com/Satnam-Singh-Analyst)
