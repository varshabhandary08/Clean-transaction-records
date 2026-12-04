# Task 01 - Clean Transaction Records

Simulated retail profitability project. Data is fictional practice data supplied with the task.
No credentials or personal information are used.

## Result
| Stage | Rows |
|---|---|
| Raw file | 525 |
| Exact duplicates removed (first copy kept) | 25 |
| Quarantined (invalid date or missing unit_price) | 17 |
| Clean rows | 483 (39 returned, 444 not returned) |

Check: 525 = 25 + 17 + 483.
Revenue (quantity x unit_price, non-returned rows only): 699,180.0

## Files
- data/retail-sales-raw.csv - original input never edited
- cleaningtransactions.ipynb - the full workflow
- output/cleaningtransactions.csv - clean CSV (original 8 columns + revenue)
- output/quarantine.csv - 17 rejected rows with a reason column
- output/quality_log.csv - quality log (what was found and what was done)
- output/validation.csv - validation tests with expected, observed, pass/fail, evidence

## Tools
Python 3, pandas, numpy, VS Code with Jupyter extension.

## Steps
1. Read the raw CSV and inspected shape, types and missing values.
2. Found 25 exact duplicate rows (every repeated order ID was an identical copy). Removed them and kept the first copy.
3. Trimmed spaces and standardised capitalisation of category labels (8 rows fixed).
4. Parsed dates strictly as YYYY-MM-DD. 10 rows had the text "invalid-date".
5. Found 8 rows with a missing unit_price.
6. Moved those rows to quarantine with a reason (ORD-0086 has both problems, so 17 rows, not 18).
7. Calculated revenue = quantity x unit_price for clean rows that were not returned.
8. Reconciled the row counts and saved the outputs.

## Assumptions and decisions
- A duplicate means all 8 columns are identical. Rows are not removed just because amounts match.
- Invalid dates are not guessed or repaired; the real date is unknown.
- Missing prices are not filled in. Prices do not follow category (for example, Home items sell at 80, 120, 250, 450 and 900), so any fill-in would be a guess.
- Returned orders (returned = 1) stay in the clean file, but their revenue is blank.
- Extra constraints used in testing: quantity must be above 0 and unit_price must be above 0. These affected no real rows.
- Rules for order_id (kept as text) and date (strict ISO YYYY-MM-DD) follow data-dictionary.xlsx.

## Validation
Three tests are in output/validation.csv: T01 normal input, T02 empty or missing input,
T03 constraint violation (synthetic test rows ORD-9001 to ORD-9004). All three passed.

## Limitations
- Revenue is understated because the 17 quarantined rows are excluded; their true values are unknown.
- Returns are a 0/1 flag, so partial refunds cannot be shown.
- Data covers 2026-01-01 to 2026-05-30 only and has no currency, tax or discount fields.
- The data is synthetic, so the results show the method and not real business performance.

## How to reproduce
1. Put retail-sales-raw.csv in data/raw/.
2. Install packages: `pip install pandas numpy openpyxl`
3. Open the notebook in VS Code and choose Kernel > Restart & Run All.