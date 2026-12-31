# Drone Flight Telemetry Analytics

**Python · SQLite · Robotics telemetry**

An end-to-end analytical workflow that generates a synthetic UAV flight, records samples in a relational database, and extracts flight metrics, phase-specific trends and threshold-based anomaly indicators.

## Data pipeline

```mermaid
flowchart TD
    A["Synthetic flight in Python"] --> B["SQLite flight_logs"]
    B --> C["SQL queries and anomaly checks"]
    C --> D["Terminal dashboard"]
    C --> E["Text report"]
    B --> F["ASCII altitude profile"]
```

The generator writes **140 samples at one-second intervals** across five simulated phases.

| Phase | Samples | Model behavior |
| --- | ---: | --- |
| Takeoff | 20 | Initial lift |
| Climb | 30 | Altitude gain |
| Cruise | 40 | Small altitude variations |
| Descent | 30 | Altitude reduction |
| Landing | 20 | Final approach and battery drain |

Each record contains a timestamp, phase, altitude, battery percentage, pitch/roll/yaw, motor RPM and synthetic GPS coordinates. Indexes cover timestamp, phase, battery and motor RPM.

## Reproduce the workflow

Requires Python 3.10+ with its standard library; no external packages. Run these commands from the repository root:

```bash
python src/setup_db.py
python src/generate_data.py
python src/dashboard.py
python src/ascii_plot.py
python src/report.py
```

The generator replaces the existing flight rows on each run. Randomized telemetry varies between runs. The generated report is written to `data/flight_report.txt`.

## Analysis examples

```sql
SELECT phase, AVG(motor_rpm) AS average_rpm
FROM flight_logs
GROUP BY phase;
```

```sql
SELECT timestamp_seconds, phase, pitch_deg, roll_deg
FROM flight_logs
WHERE ABS(pitch_deg) > 8 OR ABS(roll_deg) > 8;
```

| Indicator | Demonstration threshold |
| --- | --- |
| High tilt | Absolute pitch or roll > 8° |
| High RPM | Motor RPM > 4,200 |
| Low battery | Battery < 85% |

These are illustrative thresholds for synthetic data, not validated safety limits for real aircraft.

## Repository guide

| File | Responsibility |
| --- | --- |
| [setup_db.py](src/setup_db.py) | Schema and indexes |
| [generate_data.py](src/generate_data.py) | Synthetic flight and injected events |
| [basic_queries.py](src/basic_queries.py) | Summary statistics |
| [grouped_queries.py](src/grouped_queries.py) | Grouped SQL analysis |
| [phase_queries.py](src/phase_queries.py) | Phase-specific analysis |
| [event_queries.py](src/event_queries.py) | Event analysis |
| [anomaly_queries.py](src/anomaly_queries.py) | Threshold-based anomaly queries |
| [check_indexes.py](src/check_indexes.py) | Inspect indexes |
| [dashboard.py](src/dashboard.py) | Terminal dashboard |
| [ascii_plot.py](src/ascii_plot.py) | Altitude visualization |
| [report.py](src/report.py) | Text report |

## Scope and next steps

The dataset represents one synthetic flight; the generator is not a physics-based flight simulator. The pipeline is designed for exploration of SQL analytics. Future work includes ingestion of real flight logs, multi-flight storage, reproducible seeds, statistical anomaly detection, interactive charts and automated tests.

## Example run

A local in-memory SQLite smoke check produced the following counts from the current generator and executed the dashboard and anomaly queries successfully.

| Metric | Observed |
| --- | ---: |
| Samples | 140 |
| High-tilt rows | 3 |
| High-RPM rows | 1 |

Other measurements vary because random sampling is used. This is a focused smoke check, not a validation of physical flight dynamics.

[Engineering portfolio](https://asinghalag.github.io/)
