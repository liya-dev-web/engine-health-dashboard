# Engine Health Monitoring Dashboard

An interactive real-time dashboard simulating **GE Aerospace-style engine health monitoring** — streaming sensor telemetry, statistical anomaly detection, and predictive maintenance scheduling.


---

## Overview

In production aerospace systems, engineers monitor dozens of engine sensors simultaneously to detect anomalies before they become failures. This dashboard simulates that workflow — streaming live sensor data, flagging statistical outliers in real time, and predicting when maintenance will be required.

---

## Features

- **5 engine units** — each with a different degradation state, selectable from the dashboard
- **Real-time sensor streaming** — 8 key sensors update every 0.8 seconds
- **Online anomaly detection** — Welford Z-score algorithm with per-sensor UCL/LCL control limits displayed on time-series chart
- **Health gauge** — composite health index (0–100) with color-coded status (healthy / warning / critical)
- **Anomaly score bars** — live Z-score visualization per sensor
- **Alert feed** — timestamped event log with severity levels (INFO / WARN / CRIT)
- **Maintenance window predictor** — estimated MRO date calculated from predicted RUL
- **Controls** — Pause/Resume stream, Inject Anomaly, Reset Engine

---

## Tech Stack

- **HTML / CSS / JavaScript** — zero dependencies, runs in any modern browser
- **Chart.js** — real-time time-series and bar charts
- **Welford's online algorithm** — single-pass mean/variance for streaming anomaly detection

---

## How to Run

No server or installation required.

```bash
# Just open in browser
open project2_dashboard.html
```


---

## Project Structure

```
├── project2_dashboard.html   # Self-contained dashboard (HTML + CSS + JS)
└── README.md
```

---

## Key Concepts

- **Welford's algorithm** — computes running mean and variance in a single pass without storing history; ideal for streaming data
- **Z-score anomaly detection** — flags sensor readings that deviate beyond statistical control limits (UCL/LCL)
- **RUL → MRO scheduling** — converts predicted remaining useful life (cycles) into a calendar maintenance window
- **CMAPSS sensors** — T2, T24, T30, T50, P30, Nf, Nc, BPR (standard turbofan health indicators



