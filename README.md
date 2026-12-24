# botswana-insurance

Botswana's insurance industry by segment: **life insurers, general (short-term) insurers and reinsurers**. The data is NBFIRA's industry income statements for 2013–2025, rebuilt from the regulator's Statistical Bulletin, in BWP and US$.

This is the Botswana instance of the pan-African insurance dataset. It uses the shared `lifedata` pipeline from the per-country life repositories, extended to non-life and reinsurance, so its outputs share one schema with the Tanzania and Angola repositories and can be stacked with them.

**Country profile:** [COUNTRY_PROFILE.md](COUNTRY_PROFILE.md) has the main indicators, premium by class and every insurer's premium for the latest two years, in local currency and US dollars. The [explorer](https://claude.ai/artifact/H4sKoGhDrLMRw6oRN8cpL5)'s Country profile page shows the same for every year, and `data/processed/country_profile.csv` holds the table. Rebuild with `python tools/country_profile.py`.

**Registered companies:** the explorer lists insurers and reinsurers by year on one page, and brokers and other licensed firms on another, one type at a time. `reference/register.csv` holds the names as printed, with the source; `reference/register_counts.csv` holds the numbers the regulator (or insurers' federation) published; `data/processed/register.csv` is the joined table. `reference/register_aliases.csv` holds the names joined by hand (renames and spellings); correct it there if a link is wrong. The `basis` column says where a name comes from: `register` is a printed list for that year, `filings` or `returns` means the insurer reported figures for the year (used when no list is available, so a licensed company that did not report is missing), and `licence_date` means the year was worked out from the licence date on a later list (so companies that have since closed are missing). Individual agents are counted, not named. Rebuild with `python tools/register.py`.

**Filled gaps (asterisk):** for a year with no published list of a type of company, a company is added when it is on both the last list before the gap and the first list after it. These rows have the basis `filled` and carry an asterisk in the explorer. Gaps longer than two years are left empty; the limit is in `reference/register_options.csv`. A firm that joined or left inside the gap is missing, so the filled number is a minimum. An insurer left off a published list is also added if it reported figures for that year and is in the data before and after. Filled rows are never used to work out who joined or left. Used for 2023.

## What NBFIRA publishes

| Source | Tables used | What it gives |
|---|---|---|
| NBFIRA Statistical Bulletin 2026 (xlsx), covering 2013–2025 | 3.11 Life insurers · 3.21 General insurers · 3.31 Reinsurers | Each segment's income statement as **one industry total**, BWP million |

NBFIRA does **not** publish figures by insurer or by class of business, so there is no market share, no ranking and no line split here.

The bulletin also covers medical aid funds, but only as a balance sheet: no premium or claims. Pensions, capital markets and lending are left out.

## Coverage

| Segment | 2013–2016 | 2017–2022 | 2023–2025 (IFRS 17) |
|---|---|---|---|
| Life | GWP, ceded, NWP, investment income, expenses, profit | + gross benefits, net incurred claims, gross and net acquisition costs | Insurance revenue, service expenses, service result, profit. **No GWP or claims printed** |
| General | GWP, ceded, NWP, NEP, net claims, acquisition costs, expenses, underwriting result, profit | + gross claims, gross acquisition costs | GWP, insurance revenue, service expenses, service result, expenses, profit |
| Reinsurers | GWP, ceded, NWP, NEP, net claims, acquisition costs, expenses, profit | + gross claims | Insurance revenue, service expenses, service result, profit |

Notes:
- Life claims are net incurred claims on **all** life business, including savings and annuity benefits. The life "loss ratio" is therefore a claims ratio, not a risk-only loss ratio.
- From 2023, insurers report under IFRS 17, so ratios before and after 2023 are not comparable. For 2023–2025 the explorer shows life insurance revenue in place of gross premium, and labels it.
- NBFIRA revises earlier years in each new bulletin; the latest edition is used for every year.

## Outputs

The file names keep the shared pipeline's `life_` prefix so that every country has the same schema. They hold all three segments; the `line` column says which: `total` = life, `nl_total` = general, `re_total` = reinsurers.

| File | What |
|---|---|
| `data/processed/life_long.csv.gz` | Every value read, with sheet, row and label as printed |
| `data/processed/life_standard.csv.gz` | Every value on a standard line and measure, in BWP and US$ (World Bank annual average rates, `config/fx_usd.csv`) |
| `data/processed/life_market_by_line.csv`, `life_consolidated.xlsx` | Market views |
| `site/` | The explorer: index.html, app.js, data/explorer.json |
| `validation/` | Table inventory and summary |

## Rebuild

```bash
pip install -r requirements.txt
./run_all.sh            # downloads the sources listed in config/sources.csv, then rebuilds
./run_all.sh --offline  # rebuild from data/raw only
pytest -q
```

When NBFIRA publishes a new bulletin, add its URL to `config/sources.csv`. If a table title or row label changes, update `reference/table_map.csv` or `reference/label_map.csv`; `validation/table_inventory.csv` shows what was read.

Source: Non-Bank Financial Institutions Regulatory Authority, https://www.nbfira.org.bw/statistical-bulletin-reports/
