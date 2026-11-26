# Speedtest Dashboard

Monitor your internet connection around the clock. A small logger runs a speed test every minute and saves **ping, download and upload** to CSV, and a **Streamlit** dashboard shows the latest results as gauges plus their history, with an Excel export.

Handy for proving to your ISP that the connection really does drop at 8 PM.

## Features

- Automatic speed test every 60 seconds (via [speedtest-cli](https://github.com/sivel/speedtest-cli)), logged to `speedtest_log.csv`
- Live dashboard that refreshes every minute
- Plotly gauges for the latest ping / download / upload
- History line charts and a table of the latest results
- One-click **Excel export** of the log

## Quick start

```bash
pip install speedtest-cli streamlit streamlit-autorefresh pandas plotly openpyxl
python speedtest_dashboard_service.py
```

This starts the logger in the background and opens the dashboard at http://localhost:8501.

Or run the parts separately:

```bash
python auto_speedtest.py                      # logger only
streamlit run dashboard_speedtest_full.py     # dashboard only
```

## Files

| File | Purpose |
|---|---|
| `auto_speedtest.py` | Runs a speed test in a loop and appends results to `speedtest_log.csv` |
| `dashboard_speedtest_full.py` | Streamlit dashboard: gauges, charts, Excel download |
| `speedtest_dashboard_service.py` | Starts the logger and the dashboard together |

## Tips

- Change the interval with the `time.sleep(...)` value in `auto_speedtest.py`. Every test uses some bandwidth, so 5–15 minutes is enough for long-term monitoring.
- On a server, run `speedtest_dashboard_service.py` as a service (systemd, NSSM on Windows) so it survives reboots.
