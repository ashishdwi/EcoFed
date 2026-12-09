# Carbon-intensity data (not included)

The data we used come from [Electricity Maps](https://www.electricitymaps.com). Their licence does not allow redistribution, so obtain your own copy (free academic access is available) and keep it private.

## What the notebook expects

A file `carbon_intensity.csv` in the working directory (or in any attached Kaggle input), with hourly values:

```
datetime_utc,zone,kg_per_kwh
2025-09-28 00:00:00,IN,0.512
2025-09-28 00:00:00,DE,0.301
...
```

- `zone` must be one of `IN`, `DE`, `FR`, `US-CA`.
- `kg_per_kwh` is the **direct** (operational) carbon intensity in kg CO2e per kWh.
- At least 14 days (336 hours) are needed.

Optional: `carbon_intensity_summer.csv` in the same format for a second season.

## Converting Electricity Maps hourly exports

Download the hourly CSV for each zone (we used `IN-NO`, `DE`, `FR` and `US-CAL-CISO`), put them in one folder, then in the configuration cell set, for example:

```python
EM_DIR = "path/to/folder"
EM_FILES = {"IN": "IN-NO_2025_hourly.csv", "DE": "DE_2025_hourly.csv",
            "FR": "FR_2025_hourly.csv", "US-CA": "US-CAL-CISO_2025_hourly.csv"}
EM_START = "auto"   # or a date such as "2025-09-28"
```

The notebook then writes `carbon_intensity.csv` itself. With `EM_START = "auto"` it picks the 14-day window closest to the annual mean and the mean daily swing in all zones.
