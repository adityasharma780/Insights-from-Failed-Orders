# Gett — Insights from Failed Orders

Diagnosing ride-hailing order failures for [Gett](https://gett.com/intl/) (formerly GetTaxi) by analyzing cancellation patterns, timing, ETA behavior, and geospatial clustering of failed orders.

## Background

When a customer taps "Order" in the Gett app, the matching system offers the ride to nearby drivers. This project investigates orders that did **not** end in a completed ride — either the client cancelled (before or after a driver was assigned) or the system rejected the order outright.

## Data

Two CSV datasets (not included in this repo due to size — see `data/` note below):

- **`data_orders.csv`**
  - `order_datetime` — time of the order
  - `origin_longitude`, `origin_latitude` — order location
  - `m_order_eta` — estimated time to arrival
  - `order_gk` — order ID
  - `order_status_key` — `4` = cancelled by client, `9` = cancelled/rejected by system
  - `is_driver_assigned_key` — whether a driver had been assigned at cancellation
  - `cancellations_time_in_seconds` — seconds elapsed before cancellation
- **`data_offers.csv`**
  - `order_gk` — order ID (joins to orders)
  - `offer_id` — offer identifier

## Analysis

1. **Failure reason distribution** — orders split into cancelled-before-driver-assignment, cancelled-after-driver-assignment, and system-rejected, compared as a bar chart.
2. **Failures by hour of day** — hourly volume of failed orders to spot peak-failure windows.
3. **Cancellation timing by hour** — average time-to-cancel, with vs. without a driver assigned, after IQR-based outlier removal.
4. **ETA by hour** — how average estimated arrival time varies through the day.
5. **Bonus — geospatial clustering** — using `h3` (resolution-8 hexagons) to find the minimum set of hexes covering 80% of failed orders, visualized with `folium`.

## Tech stack

`pandas`, `numpy`, `matplotlib`, `seaborn`, `h3-py`, `folium`

## Repo structure

```
├── gett_failed_orders_analysis.ipynb   # full analysis notebook
├── requirements.txt
└── README.md
```

## Running it

```bash
pip install -r requirements.txt
jupyter notebook gett_failed_orders_analysis.ipynb
```

Place `data_orders.csv` and `data_offers.csv` in the same directory as the notebook (they're excluded from version control — see `.gitignore`).

## Source

Project prompt from [StrataScratch — Insights from Failed Orders](https://platform.stratascratch.com/data-projects/insights-failed-orders).
