# Daikibo Industries – IoT Machine Health & Breakdown Dashboard

An interactive Power BI dashboard that monitors equipment health across Daikibo Industries' global manufacturing plants, using real-time IoT sensor telemetry to surface breakdown patterns and support predictive maintenance decisions.

## 📊 Overview

Daikibo Industries operates manufacturing machines fitted with IoT sensors that continuously stream health telemetry (status and temperature). This project loads that raw telemetry data directly into Power BI and visualizes it to help operations teams quickly identify which factories and machine types experience the most breakdowns.

## 🏭 Dataset

- **160,704** sensor telemetry records
- **36** IoT-connected machines, including CNC machines, laser cutters/welders, spot welders, furnaces, metal presses, conveyor belts, air wrenches, and heavy-duty drills
- **4 factories** across **3 countries**: Japan (Tokyo, Osaka), China (Shenzhen), and Germany (Berlin)
- **~9 days** of telemetry, captured at ~10-minute intervals
- Raw format: nested JSON with fields for `deviceID`, `deviceType`, `timestamp`, `location` (country/city/area/factory/section), and sensor `data` (status/temperature)

## 🛠️ What This Project Does

- **Data loading**: Connected to and loaded the nested JSON telemetry file (location and sensor data objects) directly into Power BI using Power Query (Get Data)
- **Health tracking logic**: Built an `IsBroken` measure to flag unhealthy machine readings and quantify breakdown events
- **Interactive visuals**:
  - Clustered bar chart – Breakdowns by Factory
  - Clustered bar chart – Breakdowns by Machine Type
  - Location/factory slicer for dynamic filtering
  - KPI cards – Total Breakdowns and Total Devices Monitored

## 💡 Key Insights

- Breakdown events are rare relative to total telemetry volume, so the dashboard focuses on **comparative counts across factories and machine types** rather than raw frequency, making it easier to spot which plants or equipment categories are disproportionately affected.
- Factory-level and machine-type-level filtering allows operations teams to drill into specific plants (Tokyo, Osaka, Shenzhen, Berlin) for targeted maintenance planning.

## 📁 Files

| File | Description |
|---|---|
| `daikibo-telemetry-data.json` | Raw IoT telemetry dataset (source data) |
| `Daikibo_pbxi.pbix` | Power BI report file containing the data model and dashboard |

## 🚀 Tools Used

- **Power BI Desktop** – Power Query data load, DAX measures, dashboard/report design
- **JSON** – raw telemetry data format

## 🔮 Future Improvements

- Add a time-series trend view (breakdowns/temperature over time)
- Add a normalized **failure rate %** measure (breakdowns ÷ total readings) instead of raw counts
- Add a drill-through page for factory-level or device-level deep dives
- Add anomaly detection on temperature readings

---

*This project demonstrates end-to-end BI workflow: raw semi-structured IoT data → Power BI load → interactive dashboard → actionable insights for predictive maintenance.*
