# Are SaaS and cloud vendors reporting more incidents?

Across the same **36 vendors**, the monthly average was **164 in 2020**, peaked at **191 in 2023** and came to **167 from January through October 2026**. The series shows no sustained rise over that period.

This counts incidents that vendors posted publicly. A brief degradation and a day-long outage each count once if the vendor publishes one incident for each. You can use these data to study reporting patterns. Measuring downtime or customer impact requires other data.

[Monthly counts](data/monthly.csv) · [Panel membership](data/panel.csv) · [Individual incidents](data/incidents.csv) · [Cloud and Slack incidents](data/incidents_big.csv)

![Monthly reported incidents across the same 36 vendors, January 2020 to October 2026](exhibit1_panel_monthly.png)

## Check the numbers

Run this from the repository root with Python 3. It reads the 82 monthly observations already in Git.

```bash
python3 - <<'PY'
import csv
from collections import defaultdict
from statistics import mean

years = defaultdict(list)
with open("data/monthly.csv", newline="") as source:
    for row in csv.DictReader(source):
        years[row["month"][:4]].append(int(row["fixed_panel_36"]))
for year, values in sorted(years.items()):
    print(year, len(values), round(mean(values), 1))
PY
```

The last line should be `2026 10 167.3`. The columns after `fixed_panel_36` show individual vendors. AWS and Slack already contribute to the panel total, so adding those columns would double-count them.

## Who made the panel?

Vendors had to publish by the end of March 2020, still publish in 2026 and have no gap longer than 180 days. A long gap makes it hard to distinguish silence from a quiet period. The rule excluded Google Cloud, Loggly and Travis CI. I excluded Twilio separately because its carrier- and country-specific notices would account for 46% of the total.

See [panel.csv](data/panel.csv) for all 36 names, first and last incident dates, longest gaps and totals. The sample favors vendors with long public archives. It excludes Microsoft 365, Salesforce, Cloudflare, Datadog, Okta, Zendesk, GitLab, PagerDuty and Fastly.

## Why reporting practices matter

![Separate monthly series for AWS, Google Cloud, Azure and Slack](exhibit2_big_platforms.png)

| Platform | How to read the series |
| --- | --- |
| AWS | The December 7, 2021 us-east-1 outage appears as eight service events. The October 20, 2025 outage appears as one multi-service event. |
| Google Cloud | Its public feed dropped from a median of 15 incidents a month to ten total posts in the 15 months after July 18, 2025. Archived feeds show the same drop. |
| Azure | Public history starts in November 2021 and includes post-incident reviews. Treat earlier zeros as missing coverage. From June 2022, reviews cover only broad incidents. |
| Slack | The series averages about nine incidents a month. It includes outages and incidents and excludes notices. |

## How the data were collected

- [Statuspage](fetch.py) groups incidents by resolution month. The collector infers the start year from that month. The [date check](validate.py) matched 96% of sampled start dates exactly, with time zones accounting for most differences.
- The [cloud collector](fetch_clouds.py) combines rolling AWS and Google Cloud feeds with overlapping Internet Archive snapshots. It deduplicates events, keeps complete records from truncated snapshots and drops Google entries that only link to a parent incident.
- The same collector reads Azure’s public history and Slack’s daily pages. Multi-day Slack incidents count once.
- The analysis groups records by start month and excludes scheduled maintenance. The November 21, 2026 snapshot ends the chart in October, the last complete month.

[vendors.csv](data/vendors.csv) lists the Statuspage sources. The raw files include vendors and dates outside the fixed panel.

## Rebuild the charts

With Python 3 on macOS or Linux, run the following from the repository root. This rewrites both charts, `data/monthly.csv` and `data/panel.csv` using the saved incident records.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python plot_monthly.py
```

To refresh the raw files, run `fetch.py` and `fetch_clouds.py` with the same interpreter before plotting. Allow roughly 30 minutes for the cloud archives. Run `validate.py` for the optional date check. Vendors revise old posts, so a new fetch can change historical counts. [plot_monthly.py](plot_monthly.py) sets the date range explicitly.

## License

The [MIT license](LICENSE) covers the code. The incident records come from vendors’ public status pages and the Internet Archive. The `url` field links each Statuspage record to its source.
