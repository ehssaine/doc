**Contents**
1. Past performance data: quality controls
2. CCI past performance calculation: pipeline review
3. Past performance output: controls
4. Breakdown risk mapping: quality controls
5. CCI regulatory gaps (FCA PS25/20)
6. Appendix: faster debugging and cached data loading

---

# Past Performance Data: Quality Controls

**Context:** the `past_performance` table receives, for each share class, one monthly point from the client. Depending on the client, the value is either a **10,000-rebased price** or a **return**, and the table stores the `type` (price or return) and the `date`.

The goal: make sure every series is complete, consistent and plausible before it feeds the cumulative return, the PRIIPs past performance figures and the price chart.

---

## 1. Structure

| Check | Rule | Why |
|---|---|---|
| One type per share class | A share class is either `price` or `return`, never both | Mixed types make the series meaningless |
| No duplicates | `(share_class, date)` is unique | Duplicate months distort returns |
| Month-end dates | Every date is a month-end | Avoids misaligned months between clients |
| No gaps | No missing month between the first and last point | A gap hides a month of performance |
| No nulls | Every row has a value | |
| Coverage | Series runs from the launch date (or start of the 10-year window) up to the reporting date | Missing recent or early data changes the result |

## 2. Type consistency

**Prices**
- Strictly positive.
- First point is at, or close to, 10,000. If it isn't, check whether the anchor has to be added (see section 6).
- A "price" series with values like 0.01 or 0.05 is probably returns tagged with the wrong type.

**Returns**
- Expressed as decimals: 0.05, not 5. Any absolute value above 1 (above 100%) almost always means the client sent percentages.
- Never at or below -1 (-100%).
- A "return" series with values around 10,000 is probably prices tagged with the wrong type.

## 3. Plausibility

- Convert everything to monthly returns first: for prices, `p_t / p_(t-1) - 1`.
- Flag any month moving more than **20 to 30%** (tune the threshold by asset class: tighter for bond or money market funds, looser for equity or emerging markets).
- Flag a sudden factor of 10 or 100 between two months: usually a missing or wrong rebase.
- Flag long runs of exactly 0% returns: often stale prices copied forward.

## 4. History stability

- Compare each new delivery with the previous one for the same share class.
- Past values should not change silently: any overlapping date whose value moved beyond a small tolerance is a restatement.
- Dates present in the previous delivery but missing from the new one are also a red flag.
- Every restatement needs an explanation from the client before it is accepted.

## 5. Cross-checks (when a source is available)

- Compare yearly returns (December over previous December, minus 1) with the last published KID.
- Compare with an independent NAV source if one exists.

## 6. Building the chart series

- **Prices:** use them as they are, sorted by date. They already show the growth of 10,000.
- **Returns:** compound them into a price series: `10,000 * cumprod(1 + r)`.
- **Never compound on top of prices:** they are already cumulative.
- **The 10,000 anchor:** add your own 10,000 point only if the client's first price is not already 10,000. If it already starts at 10,000, an extra point creates a fake flat month. Ideally, place the anchor on the share class's real launch date rather than automatically one month before the first data point.
- **Later chart start:** if the chart starts after the first data point, rebase: `p / p_start * 10,000`.
- **Cumulative return:** `last price / first price - 1`.
- **Yearly returns (PRIIPs bars):** `December price / previous December price - 1`.

---

## Python sketch

Assumes a DataFrame with columns `share_class`, `date` (datetime), `type`, `value`.

```python
import numpy as np
import pandas as pd

MAX_MONTHLY_MOVE = 0.30


def check_share_class(df: pd.DataFrame) -> list[str]:
    """Run the structure, type and plausibility checks on one share class."""
    issues = []
    df = df.sort_values("date")

    types = df["type"].unique()
    if len(types) != 1:
        return [f"mixed types: {list(types)}"]

    if df["date"].duplicated().any():
        issues.append("duplicate dates")
    if not df["date"].dt.is_month_end.all():
        issues.append("dates that are not month-ends")
    if df["value"].isna().any():
        issues.append("null values")

    # "ME" on pandas >= 2.2, "M" on older versions
    expected = pd.date_range(df["date"].min(), df["date"].max(), freq="ME")
    missing = expected.difference(df["date"])
    if len(missing):
        issues.append(f"{len(missing)} missing months, first: {missing[0].date()}")

    if types[0] == "price":
        if (df["value"] <= 0).any():
            issues.append("non-positive prices")
        if df["value"].median() < 10:
            issues.append("prices look like returns: wrong type?")
        rets = df["value"].pct_change().dropna()
    else:
        if (df["value"].abs() > 1).any():
            issues.append("returns above 100%: percent instead of decimal?")
        if (df["value"] <= -1).any():
            issues.append("returns at or below -100%")
        rets = df["value"]

    big = rets[rets.abs() > MAX_MONTHLY_MOVE]
    if len(big):
        issues.append(f"{len(big)} months moving more than {MAX_MONTHLY_MOVE:.0%}")

    return issues


def compare_deliveries(new: pd.DataFrame, old: pd.DataFrame, rtol: float = 1e-6) -> pd.DataFrame:
    """Return the past values that changed between two deliveries."""
    merged = new.merge(old, on=["share_class", "date"], suffixes=("_new", "_old"))
    changed = ~np.isclose(merged["value_new"], merged["value_old"], rtol=rtol)
    return merged[changed]


def run_all_checks(df: pd.DataFrame) -> dict[str, list[str]]:
    """Check every share class and keep only those with issues."""
    results = {sc: check_share_class(g) for sc, g in df.groupby("share_class")}
    return {sc: issues for sc, issues in results.items() if issues}
```

---

# CCI Past Performance Calculation: Pipeline Review

## Current steps

1. **Input table** (`perf_input`): share class ID, type (price or return), input level (the value), and instrument ID. For a share class row, the instrument is the share class itself; for a benchmark row, it's the benchmark's instrument, mapped to itself.
2. **Run file** from the analyst: share class and production (compilation) date.
3. **Window:** the last 10 years before the production date, or everything since launch if the share class is younger.
4. **Loading:** query the share class's returns or prices, find its benchmarks through the mapping, then query each benchmark's data.
5. **Calendar:** build a monthly calendar, then `pd.merge_asof` from the calendar (left) to the client dates (right).
6. **Anchor:** under 10 years of history, put the 10,000 starting point one month before the first data point.

---

## Recommendations

### 1. One query, not one per instrument

Load every share class in the run and all its benchmarks in a single query, joined through the mapping table, then work with `groupby`. It's faster, and it fits the joblib or Parquet cache from the appendix.

```sql
-- Table and column names to adapt
SELECT p.instrument_id, p.date, p.type, p.value
FROM perf_input p
WHERE p.instrument_id IN (
    SELECT s.share_class_id FROM run_scope s
    UNION
    SELECT m.benchmark_id
    FROM breakdown_risk_mapping m
    JOIN run_scope s ON s.share_class_id = m.share_class_id
)
```

### 2. Convert everything to monthly returns first

Whatever the client sends, prices or returns, turn it into monthly returns, then build every series from the starting amount in **one uniform way**, for share classes and benchmarks alike. A single code path means fewer special cases and fewer bugs.

### 3. The `merge_asof` pitfall

By default, `merge_asof` takes the most recent client row **on or before** each calendar date. If the client skips a month, nothing fails:

- **Return clients:** if April is missing, the April 30 row picks up March's return, so March is **counted twice** and the error compounds into every point after it.
- **Price clients:** April repeats March's price, so you get a **fake flat month** with a 0% return.

```python
# Pitfall: April silently gets March's row
pd.merge_asof(calendar, client, left_on="month_end", right_on="date")

# Option A: a tolerance. Client dates are usually the last business day,
# at most a few days before the calendar month-end, so 5 days is enough.
pd.merge_asof(calendar, client, left_on="month_end", right_on="date",
              tolerance=pd.Timedelta("5D"))          # April stays empty

# Option B (preferred): convert both sides to months and do a plain merge
client["month"] = client["date"].dt.to_period("M")
calendar["month"] = calendar["month_end"].dt.to_period("M")
calendar.merge(client, on="month", how="left")       # missing month = empty row
```

**Before either option,** check that the client hasn't sent two dates in the same month. With option A, `merge_asof` silently keeps the latest one; with option B, both rows would match.

After the merge, **flag every empty month** and stop there. Don't fill it and don't compound through it. Watch for two silent fills:

- `cumprod()` skips missing values and carries on, so a gap becomes a 0% month.
- On pandas before 3.0, `pct_change()` forward-fills missing values by default. Compute `p / p.shift(1) - 1` instead.

### 4. Composite benchmarks: weight the returns, not the levels

For each month, compute the composite's return as the weighted sum of its components' monthly returns, using the composition in force that month (from the mapping's start and end dates), and only then cumulate. Weighting levels instead would let the weights drift and break when the composition changes.

- This assumes **monthly rebalancing** to the mapped weights; check it matches how the benchmark is defined.
- A composition change **in the middle of a month** needs an explicit rule (the code below applies the composition in force at month-end to the whole month) or daily data to chain exactly.
- If a component has no return for a month where it has a weight, **block**. Never re-weight the remaining components silently.

### 5. Same anchor for the share class and its benchmarks

The benchmark starts on the same date and at the same amount as the share class, so both lines start together on the chart.

- **Mid-month launch:** the share class's first return covers launch to month-end, but a benchmark's monthly return covers the whole month. Either get the benchmark's level on the launch date (daily data), or confirm the client sends an adjusted first-month benchmark return, and write down which convention each client uses.

### 6. Anchor date and starting amount (CCI rules)

- Put the starting point on the **actual launch date**, not one month before the first data point (DISC 7.1.1R, 7.2.4R(1)). For a share class older than 10 years, it goes on the month-end 10 years before the end date.
- Take the **starting amount for the product's currency** from the config (DISC 7.2.4R(2)), not a hard-coded 10,000. See the CCI regulatory gaps section.
- Confirm the **client's rebasing level** in the data spec: the first return of a price client is computed against it.

---

## Python sketch

```python
import pandas as pd


def month_end(months: pd.PeriodIndex) -> pd.DatetimeIndex:
    return months.to_timestamp(how="end").normalize()


def window_anchor(launch_date, end_date, years: int = 10) -> pd.Timestamp:
    """Start of the relevant period: the launch date, or the month-end 10 years before the end."""
    end_month = pd.Timestamp(end_date).to_period("M")
    window_start = (end_month - 12 * years).to_timestamp(how="end").normalize()
    return max(pd.Timestamp(launch_date), window_start)


def to_monthly(client: pd.DataFrame) -> pd.Series:
    """client: columns date, value for one instrument -> Series indexed by month."""
    months = client["date"].dt.to_period("M")
    dup = months[months.duplicated(keep=False)]
    if len(dup):
        raise ValueError(f"several client dates in the same month: {sorted(dup.astype(str).unique())}")
    return pd.Series(client["value"].to_numpy(), index=pd.PeriodIndex(months)).sort_index()


def monthly_returns(client: pd.DataFrame, data_type: str, anchor_date, end_date,
                    client_base: float = 10_000) -> pd.Series:
    """Monthly returns for every month ending after the anchor, up to the end date.

    Missing months stay empty: nothing is carried forward.
    client_base: the level the client rebases its prices to (confirm in the data spec).
    """
    anchor = pd.Timestamp(anchor_date)
    months = pd.period_range(anchor.to_period("M"), pd.Timestamp(end_date).to_period("M"), freq="M")
    months = months[month_end(months) > anchor]
    data = to_monthly(client)

    if data_type == "return":
        return data.reindex(months)

    prices = data.reindex(months)
    anchor_month = anchor.to_period("M")
    anchor_is_client_point = (anchor == anchor_month.to_timestamp(how="end").normalize()
                              and anchor_month in data.index)
    prev = prices.shift(1)
    # First month: previous price is the client's price on the anchor, else its rebasing level
    prev.iloc[0] = data[anchor_month] if anchor_is_client_point else client_base
    return prices / prev - 1


def build_series(rets: pd.Series, anchor_date, base: float) -> pd.Series:
    """Starting amount on the anchor date, then one point per month-end.

    Refuses missing months: cumprod() would skip them silently and turn the gap into a 0% month.
    """
    if rets.isna().any():
        missing = rets.index[rets.isna()].astype(str).tolist()
        raise ValueError(f"missing months, series not built: {missing}")
    levels = base * (1 + rets).cumprod()
    levels.index = month_end(rets.index)
    return pd.concat([pd.Series([float(base)], index=[pd.Timestamp(anchor_date)]), levels])


def composite_returns(component_rets: pd.DataFrame, mapping: pd.DataFrame,
                      tol: float = 1e-6) -> pd.Series:
    """Monthly return of a composite benchmark (monthly rebalancing to the mapped weights).

    component_rets: monthly returns, index = months, one column per benchmark_id
    mapping:        benchmark_id, weight, start_date, end_date (NaT = open),
                    for one share class and one type
    Convention: the composition in force at month-end applies to the whole month.
    """
    ends = month_end(component_rets.index)
    weights = pd.DataFrame(0.0, index=component_rets.index, columns=component_rets.columns)
    for r in mapping.itertuples(index=False):
        if r.benchmark_id not in weights.columns:
            raise ValueError(f"no returns loaded for component {r.benchmark_id}")
        end = r.end_date if pd.notna(r.end_date) else pd.Timestamp.max
        active = (ends >= r.start_date) & (ends <= end)
        weights.loc[active, r.benchmark_id] += r.weight

    off = (weights.sum(axis=1) - 1).abs() > tol
    if off.any():
        raise ValueError(f"weights don't sum to 100% in: {weights.index[off].astype(str).tolist()}")
    if (component_rets.isna() & (weights > 0)).any().any():
        raise ValueError("a component has no return in a month where it has a weight")
    return (weights * component_rets.fillna(0)).sum(axis=1)


# Per share class:
# anchor = window_anchor(launch_date, end_date)
# sc_rets = monthly_returns(sc_client, sc_type, anchor, end_date)
# bm_rets = composite_returns(component_rets.loc[sc_rets.index], sc_mapping)
# sc_series = build_series(sc_rets, anchor, base=BASE_BY_CCY[ccy])
# bm_series = build_series(bm_rets, anchor, base=BASE_BY_CCY[ccy])
```

---

# Past Performance Output: Controls

**Context:** the output is one monthly series per share class, starting at 10,000. Client prices are used as they are, and client returns are compounded from 10,000. These checks run on the output, after the calculation and before anything is published, to catch any wrong value the calculation itself could introduce.

## 1. Round trip against the client input

- **Return clients:** rebuild the expected series as `10,000 * cumprod(1 + r)` from the client returns and compare it with the output, within a tiny tolerance. In other words, the output's monthly returns must give back exactly what the client sent.
- **Price clients:** the output must equal the client prices. The only allowed differences are your 10,000 anchor (when you add it) and a rebase when the chart starts after the client's first point.
- Every output month after the first point must come from a client value: no invented point, no dropped point.

## 2. Basic shape

- The first point is exactly 10,000.
- One point per month, on month-end dates, with no gaps and no duplicates.
- The last date equals the reporting date.
- No empty, zero, negative or infinite values.
- No monthly move above the plausibility threshold. The input checks should already catch these, so a hit here means the calculation broke something.
- If the output also reports a cumulative return, it equals `last / first - 1`.

## 3. Comparison with the previous production run

- Past values must be unchanged: compare **monthly returns** rather than levels, so that a rolling 10-year start date (which rebases every point) doesn't flag the whole history.
- Only the new month(s) appear, after the previous run's last date.
- No date disappears, apart from the months that fall out of a rolling window.
- Any change to history is flagged and needs an explanation, usually a client restatement that the input history check should already have caught.

## 4. Yearly returns vs the last published KID

- Derive calendar-year returns from the output: December price over the previous December, minus 1.
- Compare them with the last published KID. The tolerance only needs to cover the rounding of the published figures, for example 0.05 percentage point for figures rounded to 0.1%.

## 5. Benchmark alignment

- The benchmark series covers exactly the same dates as the share class.
- It also starts at 10,000, so both lines start together on the chart.

## 6. Gate

- Any failure blocks publication for that share class and goes to the issues table, with the input and mapping issues.

---

## Python sketch

Each series is a pandas Series indexed by month-end date.

```python
import numpy as np
import pandas as pd

BASE = 10_000
RTOL = 1e-9


def check_output(out: pd.Series, client: pd.Series, data_type: str,
                 reporting_date, max_move: float = 0.30) -> list[str]:
    """Check one share class's output series against the client input.

    out:       the chart series produced by the calculation
    client:    the client values as received (prices or returns)
    data_type: "price" or "return"
    """
    issues = []
    out = out.sort_index()
    client = client.sort_index()
    start, end = out.index[0], out.index[-1]

    # Basic shape
    if not np.isclose(out.iloc[0], BASE, rtol=0, atol=1e-9):
        issues.append(f"first point is {out.iloc[0]}, not {BASE}")
    if out.index.duplicated().any():
        issues.append("duplicate dates")
    if not out.index.is_month_end.all():
        issues.append("dates that are not month-ends")
    missing = pd.date_range(start, end, freq="ME").difference(out.index)  # "M" on pandas < 2.2
    if len(missing):
        issues.append(f"{len(missing)} missing months, first: {missing[0].date()}")
    if end != pd.Timestamp(reporting_date):
        issues.append(f"last date {end.date()} is not the reporting date")
    if not (np.isfinite(out) & (out > 0)).all():
        issues.append("empty, zero, negative or infinite values")
    moves = out.pct_change().dropna()
    if (moves.abs() > max_move).any():
        issues.append(f"{(moves.abs() > max_move).sum()} monthly moves above {max_move:.0%}")

    # Round trip: rebuild the expected series from the client input
    if data_type == "price":
        c = client[(client.index >= start) & (client.index <= end)]
        # Chart starting on a client point -> rebase on it; anchor added by us -> base is 10,000
        base = c.loc[start] if start in c.index else BASE
        expected = c if base == BASE else c / base * BASE
    else:
        r = client[(client.index > start) & (client.index <= end)]
        expected = BASE * (1 + r).cumprod()

    out_after = out.index[out.index > start]
    exp_after = expected.index[expected.index > start]
    invented = out_after.difference(exp_after)
    dropped = exp_after.difference(out_after)
    if len(invented):
        issues.append(f"{len(invented)} output points with no client value")
    if len(dropped):
        issues.append(f"{len(dropped)} client values missing from the output")

    common = expected.index.intersection(out.index)
    if len(common) and not np.allclose(out[common], expected[common], rtol=RTOL, atol=0):
        gap = (out[common] / expected[common] - 1).abs()
        issues.append(f"output differs from client input, worst on {gap.idxmax().date()}")

    return issues


def compare_with_previous_run(new: pd.Series, old: pd.Series, rtol: float = 1e-12) -> list[str]:
    """Compare monthly returns with the previous production run (robust to a rolling start)."""
    issues = []
    new_r = new.sort_index().pct_change().dropna()
    old_r = old.sort_index().pct_change().dropna()

    common = new_r.index.intersection(old_r.index)
    changed = common[~np.isclose(new_r[common], old_r[common], rtol=rtol, atol=1e-12)]
    if len(changed):
        issues.append(f"{len(changed)} past months changed, first: {changed[0].date()}")

    removed = old.index.difference(new.index)
    removed = removed[removed >= new.index.min()]  # months leaving a rolling window are expected
    if len(removed):
        issues.append(f"{len(removed)} dates disappeared from the history")

    added = new.index.difference(old.index)
    backdated = added[added <= old.index.max()]
    if len(backdated):
        issues.append(f"{len(backdated)} dates added inside the old history")
    return issues


def yearly_returns(out: pd.Series) -> pd.Series:
    """Calendar-year returns: December over previous December, minus 1."""
    dec = out.sort_index()
    dec = dec[dec.index.month == 12]
    yr = dec.pct_change().dropna()
    yr.index = yr.index.year
    return yr


def check_against_kid(out: pd.Series, kid: dict[int, float], tol: float = 0.0005) -> list[str]:
    """kid: {year: published return as a decimal}, from the last published KID."""
    yr = yearly_returns(out)
    issues = []
    for year, published in kid.items():
        if year not in yr.index:
            issues.append(f"{year}: in the KID but not computable from the output")
        elif abs(yr[year] - published) > tol:
            issues.append(f"{year}: output {yr[year]:.2%} vs KID {published:.2%}")
    return issues


def check_benchmark_alignment(share_class: pd.Series, benchmark: pd.Series) -> list[str]:
    issues = []
    only_sc = share_class.index.difference(benchmark.index)
    only_bm = benchmark.index.difference(share_class.index)
    if len(only_sc):
        issues.append(f"{len(only_sc)} share class dates with no benchmark value")
    if len(only_bm):
        issues.append(f"{len(only_bm)} benchmark dates with no share class value")
    if not np.isclose(benchmark.sort_index().iloc[0], BASE, rtol=0, atol=1e-9):
        issues.append("benchmark does not start at 10,000")
    return issues


# Gate, per share class:
# issues = (check_output(out, client, data_type, reporting_date)
#           + compare_with_previous_run(out, previous_out)
#           + check_against_kid(out, kid_figures)
#           + check_benchmark_alignment(out, benchmark_out))
# if issues: block publication for this share class and log the issues
```

---

# Breakdown Risk Mapping: Data Quality Controls

**Context:** the `breakdown_risk_mapping` table links each share class to its benchmark(s):

| Column | Meaning |
|---|---|
| `share_class_id` | Instrument ID of the share class |
| `benchmark_id` | Instrument ID of the benchmark (or of one component) |
| `weight` | Weight of that component |
| `start_date`, `end_date` | Validity period of the line |
| `type` | `CCI benchmark 1` or `CCI benchmark 2` |

A given type can be a **composite**: several lines with different weights (e.g. 60% equity index + 40% bond index).

The goal: catch every mapping problem **before** the calculation runs, so production never computes on a broken composition.

> The code below assumes `end_date` is **inclusive** and an empty `end_date` means the line is still active. Adapt if your convention differs.

---

## 1. Weights

| Check | Rule | What it catches |
|---|---|---|
| Range | Every weight is strictly above 0 and at most 1 | Percentages sent as 50 instead of 0.5, zero or negative weights |
| Sum | For each share class, type and date, the active lines sum to 100% (within a small tolerance) | Missing component, incomplete composition, overlapping versions |

## 2. Dates

- `start_date` is filled, and `start_date <= end_date`.
- **No overlapping versions:** when a composition changes, the old lines must end the day before the new ones start. An overlap shows up as a sum above 100% or the same benchmark appearing twice.
- **No gaps:** once a share class has a mapping for a type, there is no date inside the calculation window with zero active lines.
- **Coverage:** every share class in scope has an active mapping on the reporting date, if a benchmark is mandatory for it.

## 3. Referential integrity

- `type` only takes allowed values (`CCI benchmark 1`, `CCI benchmark 2`).
- Every `share_class_id` and `benchmark_id` exists in the instrument table.
- A share class is never mapped to itself.
- The same benchmark never appears twice in one composition on the same date.
- **Benchmark data coverage:** every benchmark has prices or returns over its whole mapping period (within the calculation window). Without this, the CCI calculation breaks silently or runs on a shorter history.

## 4. History stability

Compare each new delivery with the previous one:

- **Reweighted:** a historical line whose weight changed.
- **Removed:** a historical line that disappeared.
- **Added in the past:** a new line starting before the previous delivery date (a backdated composition).
- **End date changed:** closing a line that was open-ended is normal; changing an end date that was already set is not.

Every historical change needs an explanation before it is accepted.

## 5. Making production safe

- Run all the checks **before** the calculation, as a gate.
- Write every issue to an issues table (share class, type, check, detail, severity) so it can be reviewed and traced.
- **Blocking issues** (weights, gaps, unknown IDs, missing benchmark data) exclude the share class from the run, instead of failing the whole batch.
- **Warnings** (historical changes) go to review but don't block.
- Keep the checks in the same library as the calculation, with unit tests on small hand-built mappings (a correct composite, an overlap, a gap, a 50 instead of 0.5).

---

## Python sketch

```python
import pandas as pd

ALLOWED_TYPES = {"CCI benchmark 1", "CCI benchmark 2"}
TOL = 1e-6
OPEN_END = pd.Timestamp("2099-12-31")
ONE_DAY = pd.Timedelta(days=1)
ISSUE_COLUMNS = ["share_class_id", "type", "check", "detail", "severity"]


def _issue(sc, typ, check, detail, severity="blocking"):
    return {"share_class_id": sc, "type": typ, "check": check,
            "detail": detail, "severity": severity}


def check_rows(df: pd.DataFrame, instrument_ids: set) -> list[dict]:
    """Line-level checks: type, weight range, dates, referential integrity."""
    issues = []
    for r in df.itertuples(index=False):
        sc, typ = r.share_class_id, r.type
        if typ not in ALLOWED_TYPES:
            issues.append(_issue(sc, typ, "type", f"unknown type {typ!r}"))
        if pd.isna(r.weight) or not (0 < r.weight <= 1):
            hint = " (percent instead of decimal?)" if r.weight > 1 else ""
            issues.append(_issue(sc, typ, "weight range",
                                 f"{r.benchmark_id}: weight {r.weight}{hint}"))
        if pd.isna(r.start_date):
            issues.append(_issue(sc, typ, "dates", f"{r.benchmark_id}: missing start_date"))
        elif r.end_date < r.start_date:
            issues.append(_issue(sc, typ, "dates",
                                 f"{r.benchmark_id}: end {r.end_date.date()} before start {r.start_date.date()}"))
        if r.benchmark_id == sc:
            issues.append(_issue(sc, typ, "self mapping", "share class mapped to itself"))
        if r.benchmark_id not in instrument_ids:
            issues.append(_issue(sc, typ, "unknown benchmark", str(r.benchmark_id)))
        if sc not in instrument_ids:
            issues.append(_issue(sc, typ, "unknown share class", str(sc)))
    return issues


def check_compositions(df: pd.DataFrame, calc_start, calc_end) -> list[dict]:
    """Weights sum to 100%, no gaps, no duplicate benchmark, at every date.

    Weights only change on a start date or the day after an end date,
    so checking those breakpoints covers every day in the window.
    """
    issues = []
    for (sc, typ), g in df.groupby(["share_class_id", "type"]):
        lo = max(calc_start, g["start_date"].min())
        hi = min(calc_end, g["end_date"].max())
        if lo > hi:
            continue  # mapping entirely outside the calculation window
        candidates = set(g["start_date"]) | set(g["end_date"] + ONE_DAY) | {lo}
        for d in sorted(c for c in candidates if lo <= c <= hi):
            active = g[(g["start_date"] <= d) & (g["end_date"] >= d)]
            if active.empty:
                issues.append(_issue(sc, typ, "gap", f"no active line on {d.date()}"))
                continue
            dup = active.loc[active["benchmark_id"].duplicated(), "benchmark_id"]
            if len(dup):
                issues.append(_issue(sc, typ, "duplicate benchmark",
                                     f"{sorted(set(dup))} on {d.date()}"))
            total = active["weight"].sum()
            if abs(total - 1) > TOL:
                issues.append(_issue(sc, typ, "weight sum",
                                     f"weights sum to {total:.6f} on {d.date()}"))
    return issues


def check_benchmark_data(df: pd.DataFrame, data_range: pd.DataFrame,
                         calc_start, calc_end) -> list[dict]:
    """Each benchmark has data over its whole mapping period.

    data_range: indexed by instrument ID, with first_date and last_date, e.g.
        prices.groupby("instrument_id")["date"].agg(first_date="min", last_date="max")
    With monthly data, compare against month-ends.
    """
    issues = []
    for r in df.itertuples(index=False):
        need_from = max(r.start_date, calc_start)
        need_to = min(r.end_date, calc_end)
        if need_from > need_to:
            continue
        if r.benchmark_id not in data_range.index:
            issues.append(_issue(r.share_class_id, r.type, "benchmark data",
                                 f"{r.benchmark_id}: no data at all"))
            continue
        first = data_range.at[r.benchmark_id, "first_date"]
        last = data_range.at[r.benchmark_id, "last_date"]
        if first > need_from or last < need_to:
            issues.append(_issue(
                r.share_class_id, r.type, "benchmark data",
                f"{r.benchmark_id}: data {first.date()} to {last.date()}, "
                f"needed {need_from.date()} to {need_to.date()}"))
    return issues


def compare_mapping_deliveries(new: pd.DataFrame, old: pd.DataFrame, as_of) -> list[dict]:
    """Flag changes to history (lines starting before the previous delivery date)."""
    key = ["share_class_id", "type", "benchmark_id", "start_date"]
    new = new.assign(end_date=new["end_date"].fillna(OPEN_END))
    old = old.assign(end_date=old["end_date"].fillna(OPEN_END))
    m = old[old["start_date"] < as_of].merge(
        new[new["start_date"] < as_of], on=key, how="outer",
        suffixes=("_old", "_new"), indicator=True)

    issues = []
    for r in m.itertuples(index=False):
        label = f"{r.benchmark_id} from {r.start_date.date()}"
        if r._merge == "left_only":
            issues.append(_issue(r.share_class_id, r.type, "history removed", label, "warning"))
        elif r._merge == "right_only":
            issues.append(_issue(r.share_class_id, r.type, "history added", label, "warning"))
        else:
            if abs(r.weight_old - r.weight_new) > TOL:
                issues.append(_issue(r.share_class_id, r.type, "history reweighted",
                                     f"{label}: {r.weight_old} -> {r.weight_new}", "warning"))
            if r.end_date_old != r.end_date_new and r.end_date_old != OPEN_END:
                issues.append(_issue(r.share_class_id, r.type, "history end date changed",
                                     f"{label}: {r.end_date_old.date()} -> {r.end_date_new.date()}",
                                     "warning"))
    return issues


def run_mapping_checks(df, instrument_ids, data_range, calc_start, calc_end,
               previous=None, previous_as_of=None) -> pd.DataFrame:
    """Run every check and return one issues table."""
    df = df.assign(end_date=df["end_date"].fillna(OPEN_END))
    issues = check_rows(df, instrument_ids)
    valid = df.dropna(subset=["start_date"])
    issues += check_compositions(valid, calc_start, calc_end)
    issues += check_benchmark_data(valid, data_range, calc_start, calc_end)
    if previous is not None:
        issues += compare_mapping_deliveries(df, previous, previous_as_of)
    return pd.DataFrame(issues, columns=ISSUE_COLUMNS)


# Production gate: exclude share classes with blocking issues
# report = run_mapping_checks(mapping, instrument_ids, data_range, calc_start, calc_end)
# blocked = set(report.loc[report["severity"] == "blocking", "share_class_id"])
# to_compute = mapping[~mapping["share_class_id"].isin(blocked)]
```

---

# CCI Regulatory Gaps (FCA PS25/20, DISC sourcebook)

**What this is:** the controls and conventions above, checked against the FCA's final Consumer Composite Investments rules (PS25/20; the rules themselves are in Appendix 1, the new DISC sourcebook). The regime has been optional since 6 April 2026 and is fully in force from **8 June 2027**.

> The rules were read through a summarising tool, not word for word. Check the exact wording in the PDF before quoting a rule number to a client or the partner.

---

## 1. Things to change

| Topic | Rule | What the rule says | Current approach | Action |
|---|---|---|---|---|
| Starting amount | DISC 7.2.4R(2) | £10,000 for sterling products. Other currencies: a similar amount, cleanly divisible by 1,000 | 10,000 hard-coded | Base amount per currency in a config table, agreed with compliance; every check reads it from there |
| Mid-month launch | DISC 7.1.1R(2), 7.2.4R(1) | The relevant period starts at launch (for under 10 years of history), with at least one datapoint on the last day of each month | 10,000 placed on the previous month-end | Put the 10,000 point on the launch date, then the month-end points. Month-end points are a minimum, so the extra point is allowed |
| Gaps | DISC 7.1.1R(2), 7.2.4R(1) | At least one datapoint per month-end over the whole relevant period | Client flag: show the gap, or show only what comes after the last gap | Write down the justification for each client, agreed with compliance, and log which option each client uses |
| End date | DISC 7.1.1R(2)(a) | The period ends no earlier than 60 days before the preparation or review date | Last date = reporting date | Keep it as the internal rule, and add the regulatory check: end date within 60 days of the preparation date |
| Published cross-check | — | PRIIPs KIDs show yearly bars; the CCI product summary shows a line graph | Output compared with the last KID | For CCI, compare with the last published product summary instead |

---

## 2. Controls to add

### Past performance

- **Short history:** under 3 months, the graph may be omitted with a statement that there isn't enough performance information (DISC 7.2.3R). One year or less: an extra short-period warning is required (DISC 7.2.2R). Flag both cases.
- **Reinvested income (DISC 7.1.3R):** performance assumes distributable income is reinvested. For distributing share classes, check for drops around ex-dividend dates, and ask the client to confirm total-return data in the data spec.
- **Net of costs and charges (DISC 7.2.4R(3)):** confirm in the data spec. NAV-based data usually is.
- **Consistent pricing basis (DISC 7.1.1R(4)):** the same basis over the whole period. Flag any change of price source or price type.
- **Disclosure fields (DISC 7.1.5R):** year the product was launched, relevant period, data source, and a currency explanation with a currency fluctuation warning where relevant. Check these are filled for every share class.
- **Feeder funds (DISC 7.5.3R):** use the feeder's own data, not the master fund's. Flag feeders mapped to master data.
- **Proxies and pro forma track records (DISC 7.5.4R):** in what was read, simulated past performance on the graph is mentioned for benchmarks only, and only if it helps the consumer understand. Check where the library's proxies and pro forma track records feed the past performance graph, as opposed to the risk score only.
- **Graph format (DISC 7.2.5R):** linear (not logarithmic), currency on the Y-axis, calendar years on the X-axis, whole-number values. Check the output rounding.
- **Disclaimer (DISC 7.2.2R):** a prominent warning that past performance is not a guide to future performance.

### Benchmarks

- **Role from the prospectus (DISC 7.3.1R to 7.3.3R, 7.3.6R):** for UCITS and other authorised funds, a target or constraining benchmark named in the prospectus must appear on the graph. Comparator benchmarks are optional (DISC 7.3.7G), and for certain funds must match the prospectus. Add a **role** column (target, constraining, comparator) to the mapping table, reconcile it with the prospectus, and block when a target or constraining benchmark is missing.
- **Explanation (DISC 7.3.4R, 7.3.5R):** say why the benchmark was chosen, or, if there is none, say so and explain how investors can assess performance. Check the text is present.
- **Material change of objectives (DISC 7.5.1R, 7.5.2G):** mark it on the graph with a warning that earlier performance was achieved under different circumstances, and use a benchmark consistent with the strategy before and after. Add a material-change date per share class, and check benchmark switch dates line up with it.
- **Simulated benchmark history (DISC 7.5.4R):** only if it helps understanding.
- **Other products (DISC 7.4.2R to 7.4.5R):** a benchmark is optional, but must be relevant and explained.

### Risk and return score (DISC 5)

- **Frequency (DISC 5.2.1R):** weekly prices, or monthly only if weekly isn't reasonably obtainable. If the library uses the clients' monthly data, record the reason for each share class.
- **Window (DISC 5.2.1R, 5.2.4R):** 10 consecutive years ending no earlier than 60 days before preparation, so exactly **520 weekly** or **120 monthly** returns, annualised accordingly.
- **Short history (DISC 5.2.2R):** simulate the missing years; use an appropriate benchmark only if simulation can't reasonably be done. Record which method was used.
- **Consistency (DISC 5.2.3R):** the same pricing basis and simulation approach across the 10 years.
- **Bands (DISC 5.4.1R):** classes 1 to 10 on annualised volatility. Unit-test the class at every band boundary.
- **Pre-set and adjusted scores (DISC 5.5, 5.6):** check whether any client products fall under the pre-set minimum scores or the adjustment rules (capital protection, illiquidity), and log each adjustment.

### Governance and records

- **Review (DISC 3.2.2R, 3.2.4R):** at least once every 12 months, plus a review when certain events happen. Track the last review date per product and flag anything older than 12 months.
- **Retention:** product summaries at least 3 years (DISC 3.2.6R); risk score calculations and adjustments at least 5 years (DISC 5.6.8R, 5.7.3R); the rationale for a representative share class at least 3 years after last use (DISC 2A.4.8R, 2A.4.9R). Align the run archive with this.

---

## 3. Already in line

- Month-end datapoints, and a line graph starting from a hypothetical amount.
- Benchmark changes over time, and composite benchmarks with weights.
- Mergers: performance from before a merger is no longer required (PS25/20, 6.6 to 6.7).

---

## Python sketch for the new checks

```python
import pandas as pd

# Base amount per currency, to agree with compliance.
# GBP is fixed by the rule; other currencies must be "similar" to £10,000 and divisible by 1,000.
BASE_BY_CCY = {"GBP": 10_000, "EUR": 10_000, "USD": 10_000, "CHF": 10_000}


def check_base_amount(ccy: str, gbp_per_unit: float, max_deviation: float = 0.30) -> list[str]:
    """gbp_per_unit: reference FX rate (GBP value of 1 unit of ccy).
    max_deviation is an internal threshold for "similar", to agree with compliance."""
    base = BASE_BY_CCY.get(ccy)
    if base is None:
        return [f"no base amount configured for {ccy}"]
    issues = []
    if ccy == "GBP" and base != 10_000:
        issues.append("GBP base must be exactly 10,000 (DISC 7.2.4R(2))")
    if base % 1_000:
        issues.append(f"{ccy} base {base} is not divisible by 1,000")
    gbp_value = base * gbp_per_unit
    if abs(gbp_value / 10_000 - 1) > max_deviation:
        issues.append(f"{ccy} base {base:,} is worth about £{gbp_value:,.0f}, not similar to £10,000")
    return issues


def check_period_end(end_date, preparation_date, max_days: int = 60) -> list[str]:
    lag = (pd.Timestamp(preparation_date) - pd.Timestamp(end_date)).days
    if lag < 0:
        return ["period ends after the preparation date"]
    if lag > max_days:
        return [f"period ends {lag} days before preparation, more than {max_days} (DISC 7.1.1R)"]
    return []


def history_flags(launch_date, end_date) -> list[str]:
    launch, end = pd.Timestamp(launch_date), pd.Timestamp(end_date)
    if end < launch + pd.DateOffset(months=3):
        return ["under 3 months: graph may be omitted with an 'insufficient information' statement (DISC 7.2.3R)"]
    if end <= launch + pd.DateOffset(years=1):
        return ["1 year or less: short-period warning required (DISC 7.2.2R)"]
    return []


def check_risk_window(returns: pd.Series, frequency: str, preparation_date) -> list[str]:
    """returns: periodic returns used for the risk score, indexed by date."""
    expected = {"weekly": 520, "monthly": 120}[frequency]
    issues = []
    if len(returns) != expected:
        issues.append(f"{len(returns)} {frequency} returns, expected {expected} (10 years)")
    issues += check_period_end(returns.index.max(), preparation_date)
    if frequency == "monthly":
        issues.append("info: monthly data, record why weekly prices aren't reasonably obtainable (DISC 5.2.1R)")
    return issues


def check_benchmark_roles(mapping: pd.DataFrame, prospectus: pd.DataFrame, as_of) -> pd.DataFrame:
    """Target and constraining benchmarks from the prospectus must be mapped on the as-of date.

    mapping:    share_class_id, benchmark_id, start_date, end_date (NaT = open)
    prospectus: share_class_id, benchmark_id, role ("target" / "constraining" / "comparator")
    """
    as_of = pd.Timestamp(as_of)
    active = mapping[(mapping["start_date"] <= as_of)
                     & (mapping["end_date"].isna() | (mapping["end_date"] >= as_of))]
    required = prospectus[prospectus["role"].isin(["target", "constraining"])]
    merged = required.merge(active[["share_class_id", "benchmark_id"]].drop_duplicates(),
                            on=["share_class_id", "benchmark_id"], how="left", indicator=True)
    return merged.loc[merged["_merge"] == "left_only", ["share_class_id", "benchmark_id", "role"]]
```

**Sources**
- [PS25/20 final rules (PDF)](https://www.fca.org.uk/publication/policy/ps25-20.pdf)
- [PS25/20 overview page, FCA](https://www.fca.org.uk/publications/policy-statements/ps25-20-supporting-informed-decision-making-final-rules-consumer-composite-investments)

---

# Appendix: Faster debugging and cached data loading

## Cache the SQL loading with joblib

The first run queries the database and saves the DataFrames to disk. Every later call with the same arguments loads them straight from the `cache` folder, with no SQL at all. Reading from local disk takes seconds or less, compared with a network round trip to the database.

```python
import pandas as pd
from joblib import Memory
from sqlalchemy import create_engine

memory = Memory("cache", verbose=0)


@memory.cache
def load_past_performance(reporting_date: str) -> pd.DataFrame:
    # Create the connection INSIDE the function:
    # a connection object passed as an argument can't be hashed for the cache key.
    engine = create_engine("...")
    query = "SELECT share_class, date, type, value FROM past_performance WHERE date <= %(d)s"
    return pd.read_sql(query, engine, params={"d": reporting_date})


df = load_past_performance("2026-12-31")  # first run: database; next runs: disk
```

- **Arguments are the cache key:** only pass simple values (dates, IDs, strings), never the connection.
- **Code changes:** joblib invalidates the cache when the function's code changes.
- **Fresh data:** call `memory.clear()` or delete the `cache` folder when the database has new deliveries.
- **Don't commit the cache:** add `cache/` to `.gitignore`.

## Alternative: Parquet files

For very large DataFrames, saving them yourself as Parquet can be faster than joblib's default pickling, and the files can be opened by other tools.

```python
from pathlib import Path

import pandas as pd

CACHE = Path("cache")


def load_cached(name: str, loader) -> pd.DataFrame:
    path = CACHE / f"{name}.parquet"
    if path.exists():
        return pd.read_parquet(path)
    df = loader()
    CACHE.mkdir(exist_ok=True)
    df.to_parquet(path)
    return df


df = load_cached("past_performance", lambda: load_from_db())  # load_from_db = your SQL function
```

Requires `pyarrow` (`pip install pyarrow`).

## Keep the data in memory between runs

Load the data once in a Jupyter notebook or the VS Code Interactive Window (`# %%` cells), then rerun only the function being debugged. The DataFrames stay in memory, so there is no reload at all.

## Speed up the debugger start (10 to 30 seconds)

- **`"justMyCode": true`** in `launch.json`, so the debugger doesn't step into library code.
- **Heavy imports:** pandas, SQLAlchemy and similar add startup time; import only what each module needs.
- **Python 3.12 or later:** debugpy is noticeably faster on recent versions.
- **Antivirus:** on a corporate laptop, real-time scanning of the virtual environment is often the hidden cause; ask IT to exclude the `.venv` folder if possible.

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: current file",
      "type": "debugpy",
      "request": "launch",
      "program": "${file}",
      "console": "integratedTerminal",
      "justMyCode": true
    }
  ]
}
```
