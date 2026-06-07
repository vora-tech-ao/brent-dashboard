# Brent Dashboard

*Oil price visualization. Built as a public demo by VORA.*

---

## What this is

A dashboard that tracks historical Brent crude oil prices (1987–present). It exists to show how VORA approaches data visualization for the oil & gas sector — clean, fast, and usable in low-connectivity environments.

This is a **demonstration project**, not a commercial product. The code is public. The lessons apply to real operational dashboards.

---

## What it does

- Historical price chart (interactive)
- Geopolitical event annotations
- Date range filtering
- Summary metrics (min, max, current)
- Annual average breakdown

---

## Tech stack

Python · Streamlit · Plotly · Pandas

---

## Run it locally

```bash
git clone https://github.com/vora-tech-ao/brent-dashboard.git
cd brent-dashboard
pip install -r requirements.txt
streamlit run app.py
