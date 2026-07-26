# Dataset — README

All files in this folder are **synthetic (fabricated) data**, created to simulate
the shape and structure of real Karnataka State Crime Records Bureau (SCRB) /
CCTNS records for prototype and demo purposes.

**None of this is real data.** No real FIRs, real accused persons, real phone
numbers, or real crime statistics are included. Station and district names use
real Karnataka place names as labels only — they are not linked to any actual
police station's real records.

| File | Contents |
|---|---|
| `stations.json` | 7 fictional police stations with district and coordinates |
| `persons.json` | 10 fictional persons of interest with phone/address fields |
| `fir_records.json` | 14 fictional FIR (case) records linking stations, crime type, and accused persons |
| `network_links.json` | Relationship edges between persons (shared phone/address) used for network analysis |
| `district_hotspots.json` | Fabricated aggregate crime counts per district for the hotspot view |

## Why synthetic data

Real CCTNS/KSP crime data is restricted and not something a hackathon team
should attempt to access or scrape. Using a fabricated dataset that mirrors
the real schema is the standard, expected approach for this kind of prototype
— it lets the system's logic (queries, network analysis, hotspot detection,
forecasting) be demonstrated without touching sensitive real records.

## Extending this dataset

To add more records, follow the existing field structure in each file. If you
connect this to a real backend later, this JSON shape maps directly onto
what a relational schema (`stations`, `persons`, `fir_records`) plus a graph
schema (`network_links`) would look like.
