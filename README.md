# China futures exchange holidays (SHFE, INE, DCE, CZCE, GFEX, CFFEX)

**Next closure: New Year’s Day — closed 2027-01-01 to 2027-01-03, reopens 2027-01-04; night sessions resume 2027-01-04** (SHFE, INE, DCE, CZCE, GFEX, CFFEX).

Every closure, reopening day and first night session back for China's six futures exchanges, as CSV and JSON, updated automatically from each exchange's own notice.

| Holiday | Closed | Reopens | Night session back | Exchanges |
|---|---|---|---|---|
| New Year’s Day | 2027-01-01 → 2027-01-03 | 2027-01-04 | 2027-01-04 | SHFE, INE, DCE, CZCE, GFEX, CFFEX |
| Spring Festival | 2027-02-05 → 2027-02-14 | 2027-02-15 | 2027-02-15 | SHFE, INE, DCE, CZCE, GFEX, CFFEX |
| Qingming Festival | 2027-04-03 → 2027-04-05 | 2027-04-06 | 2027-04-06 | SHFE, INE, DCE, CZCE, GFEX, CFFEX |
| Labour Day | 2027-05-01 → 2027-05-05 | 2027-05-06 | 2027-05-06 | SHFE, INE, DCE, CZCE, GFEX, CFFEX |

Chinese New Year 2027 by market, including Hong Kong, Stock Connect and the last night session before the holiday: https://marketsopen.today/holidays/2027/chinese-new-year

## Files

- `data/holidays-2026.csv` · `data/holidays-2026.json` — 42 rows, data_version `2026.10.22-rc.1`
- `data/holidays-2027.csv` · `data/holidays-2027.json` — 42 rows, data_version `2026.10.22-rc.1`

```python
import pandas as pd
h = pd.read_csv('https://raw.githubusercontent.com/futuresclock/china-futures-calendar/main/data/holidays-2027.csv')
h[h.market_id == 'SHFE'][['holiday_name', 'closed_from', 'closed_to', 'reopens_on', 'night_session_resumes_on']]
```

Columns: `closed_from`/`closed_to` include adjoining weekends; `night_session_resumes_on` is the first trading day with a night session after the break; `source_url` is the exchange notice.

## Live calendar and alerts

- Year view with sources: https://marketsopen.today/holidays/2027
- Every market, every date, API: https://marketsopen.today/data
- Change alerts, webhook and a self-updating calendar subscription: Markets Open Pro

## License

CC BY 4.0. Attribute **Markets Open (https://marketsopen.today)** and keep `data_version` (current: `2026.10.22-rc.1`). Dates are restated facts; exchange notices are linked, not reproduced.
