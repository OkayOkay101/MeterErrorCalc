# Meter Error Calculator (`MeterErrorCalc`)

[English](README.md) | [ภาษาไทย](README_TH.md)

## Overview

Streamlit calculator for electrical meter percentage error (`% Error`), comparing before-fix and after-fix three-rate (`Rate A`, `Rate B`, `Rate C`) power measurements.

## Features

- **Before-Fix & After-Fix Input Tabs**: Enter `Voltage (V)`, `Current (I)`, and `Power Factor (PF)` for `Rate A`, `Rate B`, and `Rate C` at 4-decimal precision (`0.0001` step; blank inputs default to `0.0`).
- **Per-Rate Power Calculation**: Computes `kW = (V * I * PF) / 1000` for each rate (displayed to 6 decimal places) and sums all three rates.
- **Summary & Error Analysis Tab**:
  - Computes `((total_old / total_new) - 1) * 100` when `total_new > 0` (otherwise `0.0`).
  - Flags whether the meter is running **Fast** (`> 0%`), **Slow** (`< 0%`), or accurate (`0%`).
  - Renders a per-rate comparison table (`Rate A`, `Rate B`, `Rate C`, and `Total`) with before-fix, after-fix, and `kW` difference values.

## Tech Stack

- Python 3
- `streamlit`
- `pandas`

## Project Structure

| Path | Purpose |
|---|---|
| `file.py` | Streamlit application entry point |

## Setup and Usage

Create a virtual environment, install dependencies, and start the Streamlit app:

```bash
python -m venv .venv
.venv\Scripts\activate            # macOS / Linux: source .venv/bin/activate
pip install streamlit pandas
streamlit run file.py
```

## License

No license file is currently included in this repository.
