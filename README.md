# NZ Port & Maritime Logistics Control Tower

A Power BI dashboard analysing container throughput and crane/ship productivity
across six New Zealand ports, built on Ministry of Transport FIGS data.

> Built with AI assistance (Gemini), then audited and corrected: weighted
> productivity rates, a proper date table, and a defined default period.
> The fixed version is the Power BI Project in `powerbi/Port Operations Fixed/`.
> The `.pbix` and screenshots at the repo root are the pre-fix versions until
> regenerated in Power BI Desktop (see "How to run").

## Question

Which NZ ports carry the container trade, is the network growing, and
where is crane productivity a bottleneck?

## Answer

Trade is concentrated: in the latest four quarters where all six ports
report (2024 Q3–2025 Q2), the network handled **1,915,116 containers**,
up **4.1%** year-on-year, and Tauranga alone moved **746,628 (39%)** with
a container-weighted crane rate of **29.33** and ship rate of **67.37**.
Tauranga + Auckland together account for roughly **65%** of historical
throughput. Weighted rates matter: simple averages of quarterly rates
overstate productivity at ports whose small quarters were fast.

**So what:** network capacity risk is concentrated in two ports, and
growth comparisons must use a period where Auckland actually reports —
defaulting to the latest quarters silently drops Auckland (no data after
2025 Q2 in this extract) and fabricates a double-digit decline.

## Data

- **Source:** Ministry of Transport, Freight Information Gathering System (FIGS),
  port container handling.
- **Grain:** one row per port per quarter — 421 rows, 6 ports, 2009 Q1–2026 Q3.
- **Known gaps:** Auckland has no data after 2025 Q2 in this extract
  (66 of 71 quarters); 3 rows have blank measures. Quarterly data — not real-time.

## Model

Star schema: `Fact_Port_Operations` (containers, crane rate, ship rate,
vessel rate) with `Dim_Port` (port, island) and `Dim_Date` (marked date table).
A calculation group, **Time Intelligence**, provides Current / SPLY / YTD /
YoY % views of every measure from one definition.

## Dashboard Preview

Main Dashboard

![main dashboard](/screenshots/Main_Dashboard.png)


Tooltips

![tooltip1](/screenshots/Tooltip%201.png)
![tooltip2](/screenshots/Tooltip%202.png)

Key measures:

- **Total Containers** — `SUM(Fact_Port_Operations[Containers])`
- **Avg Crane Rate / Avg Ship Rate** — container-weighted
  (total containers ÷ implied crane/ship hours), not a simple average of
  quarterly rates, so large quarters count proportionally.
- **Network YoY Growth %** — current period vs same period last year,
  formatted as a percentage.
- **Port Health Status** — illustrative thresholds (crane rate < 25
  bottleneck, < 30 moderate, otherwise optimal); not an industry standard.

## Default period

The report opens on **2024 Q3–2025 Q2**, the latest four quarters where all
six ports report. Defaulting to the absolute latest quarters would silently
drop Auckland and distort YoY. Change the Period slicer to explore other
periods; the trend chart always shows full history.

Check figures for the default period: Total Network Containers **1,915,116**,
YoY **4.1%**; Tauranga 746,628 containers, weighted crane rate 29.33,
ship rate 67.37.

## How to run

1. Open `powerbi/Port Operations Fixed/Port Operations Fixed.pbip` in
   Power BI Desktop.
2. **Transform data → Manage parameters → CsvPath**: set the full path to
   `FIGS port container handling.csv` inside the project folder.
   Paste the path **without quote marks** — quotes cause
   "Illegal characters in path".
3. **Home → Refresh**, then check the figures above.
4. **File → Save as → Power BI file (.pbix)** to produce the fixed PBIX.

## Limitations

- FIGS is quarterly and published with a lag; no live/real-time feed.
- Auckland's missing recent quarters limit network comparisons after 2025 Q2.
- Health-status thresholds are illustrative, chosen from the data spread.
- Crane/ship rates are quarterly averages from FIGS; weighting approximates
  hours as containers ÷ rate.
