# US Active Trucking Fleets & Motor Carriers Sample Dataset (FMCSA 2026)

A clean, deduplicated, 500-row sample CSV of active U.S. commercial trucking companies and motor carriers extracted from the official **U.S. Department of Transportation (DOT) FMCSA Active Motor Carrier Census (`kjg3-diqy`)**, covering all 50 U.S. states plus Washington, D.C.

- **Live Web Directory & Interactive Pack Finder:** https://fleets.b2binsights.io
- **2026 US Active Trucking Fleets Census Report:** https://fleets.b2binsights.io/reports/us-trucking-fleets-census-2026
- **Free USDOT Number Lookup Tool & JSON API:** https://fleets.b2binsights.io/usdot-lookup
- **How to Download FMCSA SAFER Database to CSV (Guide):** https://fleets.b2binsights.io/fmcsa-safer-csv-export
- **Download Latest Unmasked 500-Row Sample CSV:** https://fleets.b2binsights.io/sample/download

---

## Full Cleaned Dataset Telemetry (Snapshot 2026-12-07)

| Metric | Verified Count |
| :--- | :--- |
| **Total Cleaned Active Carriers** | **165,441** |
| **Verified Business Emails** | **111,694** (67.5%) |
| **Normalized 10-Digit US Phones** | **164,024** (99.1%) |
| **Total Commercial Power Units (Trucks)** | **2,751,807** |
| **Total Registered Drivers** | **1,838,603** |
| **Commercial Fleets (5+ Trucks)** | **23,984** |
| **New 2025–2026 USDOT Authorities** | **39,260** |
| **Hazmat Authorized Carriers** | **877** |

Browse live state breakdowns such as [Texas Active Trucking Fleets (12,002 carriers)](https://fleets.b2binsights.io/states/texas) or [Texas 5+ Truck Commercial Fleets](https://fleets.b2binsights.io/fleets/texas/commercial-fleets-5-plus).

---

## Files in This Repository

- `us-active-trucking-fleets-500-sample.csv` — 500 unmasked, verified active motor carriers sampled across all 50 states + D.C. (25 columns, UTF-8 CSV).

## CSV Schema (25 Columns)

| Column | Type | Description |
| :--- | :--- | :--- |
| `dot_number` | Integer | Unique US DOT Motor Carrier number (primary key) |
| `legal_name` | String | Registered legal entity name |
| `dba_name` | String | Doing-Business-As trade name (if filed) |
| `carrier_operation` | String | FMCSA operation classification (`A` Interstate, `B` Intrastate Hazmat, `C` Intrastate Non-Hazmat) |
| `phy_street` | String | Physical street address |
| `phy_city` | String | Normalized physical city |
| `phy_state` | String | 2-letter US state/DC code |
| `phy_zip` | String | Physical postal ZIP code |
| `telephone` | String | Normalized North American phone `(XXX) XXX-XXXX` |
| `email_address` | String | Regex-verified contact email (disposable/placeholder domains removed) |
| `email_domain` | String | Extracted domain for B2B enrichment |
| `power_units` | Integer | Active truck/tractor count |
| `drivers_total` | Integer | Total reported drivers |
| `mcs150_mileage` | Integer | Last MCS-150 reported annual mileage |
| `recent_mileage` | Integer | Recent audited annual mileage |
| `add_date` | Date | Initial USDOT authority registration date |
| `mcs150_date` | Date | Most recent MCS-150 biennial update filing date |
| `is_for_hire` | 0 / 1 | Authorized or exempt for-hire freight carrier |
| `is_private` | 0 / 1 | Private corporate fleet |
| `is_hazmat` | 0 / 1 | Hazardous materials authorized flag |
| `is_passenger` | 0 / 1 | Passenger carrier flag |
| `is_fleet_5plus` | 0 / 1 | Commercial fleet with 5 or more power units |
| `is_owner_op` | 0 / 1 | Single-truck owner-operator (`power_units = 1`) |
| `is_interstate` | 0 / 1 | Interstate operating authority (`carrier_operation = A`) |
| `is_new_authority` | 0 / 1 | Newly granted USDOT authority (2025–2026) |

---

## Quick Start (Python / pandas & SQLite)

```python
import pandas as pd

df = pd.read_csv("us-active-trucking-fleets-500-sample.csv")
print(df.shape)

# Filter commercial fleets with 5+ trucks and corporate email domains
commercial = df[(df["is_fleet_5plus"] == 1) & (df["email_address"].notna())]
print(commercial[["dot_number", "legal_name", "phy_city", "phy_state", "power_units", "email_address"]].head(10))
```

```sql
-- Inspect top states in SQLite (.import us-active-trucking-fleets-500-sample.csv fleets)
SELECT phy_state, COUNT(*) AS carriers, SUM(power_units) AS total_trucks
FROM fleets
GROUP BY phy_state
ORDER BY carriers DESC
LIMIT 10;
```

---

## Need the Full 165,441-Carrier Dataset? (Zero Subscription)

Download clean, instant one-time CSV packs without recurring contracts or sales calls:

- **$39** — Single State × Segment CSV Pack (e.g., Commercial 5+ Truck Fleets, Hazmat, New Authorities)
- **$79** — Complete Single State Active Fleets CSV
- **$199** — Full Nationwide Master Dataset (165,441 active carriers)

Explore pricing, industry playbooks & live comparisons:
- **Browse All 51 States:** https://fleets.b2binsights.io/states
- **Truck Insurance Leads CSV:** https://fleets.b2binsights.io/use-cases/truck-insurance-leads
- **Freight Factoring Leads CSV:** https://fleets.b2binsights.io/use-cases/freight-factoring-leads
- **5+ Truck Commercial Fleets & ELD Leads:** https://fleets.b2binsights.io/use-cases/eld-fleet-software-leads
- **Compare Pricing vs Subscriptions:** https://fleets.b2binsights.io/fleetseek-alternative
- **Data Cleaning Methodology:** https://fleets.b2binsights.io/data-quality

## License

The 500-row sample CSV in this repository is compiled from public-domain U.S. Department of Transportation (FMCSA) filings and released under **CC0 1.0 Universal (Public Domain Dedication)**.
