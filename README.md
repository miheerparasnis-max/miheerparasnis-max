<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1020,50:1d3b8b,100:14b8a6&height=190&section=header&text=Miheer%20Parasnis&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=Embedded%20systems%20%C2%B7%20iOS%20%C2%B7%20Applied%20AI%20%C2%B7%20Geospatial%20data&descSize=17&descAlignY=60" alt="Miheer Parasnis" />

<a href="https://github.com/miheerparasnis-max">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=14B8A6&center=true&vCenter=true&width=760&lines=Evidence-first+engineering+for+safety+and+accessibility;NASA+NISAR+%2B+OPERA+radar+pipelines+in+Python;BLE+firmware+%E2%86%92+SwiftUI+%E2%86%92+alert+backend;Software+that+refuses+to+overclaim" alt="Typing intro" />
</a>

<br/>

![Houston, TX](https://img.shields.io/badge/Houston%2C%20TX-0b1020?style=flat-square&logo=googlemaps&logoColor=14b8a6)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/miheer-parasnis-82298b402)

</div>

---

## About

I am a high school builder in Houston working at the boundary between hardware, mobile software, and data systems. My projects start from a concrete problem (outdoor workers in extreme heat, land subsidence under a flood-prone city, previewing art on a real wall) and are built around one rule: **the software must state exactly what its evidence supports, and nothing more.**

That rule shows up in the code. TerraGauge withholds a subsidence rate when the radar network has no loop closure, and Thermyx's README says it is a supervised prototype, not a medical device.

---

## Selected work

| Project | Domain | Stack | Status |
|---|---|---|---|
| [**TerraGauge Houston**](https://github.com/miheerparasnis-max/TerraGauge-Houston) | Geospatial, InSAR, GNSS | Python, React, Vite, TypeScript, MapLibre | Provisional build, reference region unreviewed |
| [**Thermyx**](https://github.com/Thermyx/Thermyx) | Embedded, BLE, iOS, backend | XIAO ESP32-C3, Swift, SwiftUI, Node, SQLite | Supervised prototype |
| [**WallView**](https://github.com/miheerparasnis-max/WallView) | AR | Swift, ARKit | Prototype |
| **Wayfare** | iOS screen-time control | Swift | Private development |

---

## TerraGauge Houston

> Which Houston zones should be investigated first for ground motion, and exactly why?

An evidence-first monitoring-priority system. It fuses NASA NISAR line-of-sight radar, historic OPERA Sentinel-1 displacement, HoustonNet GPS, USGS groundwater and extensometer records, and FEMA flood zones into 1 km cells, then ranks them with transparent rules and a confidence label.

```mermaid
flowchart LR
  A[NISAR L2 GUNW<br/>5 pairs, 6 dates] --> I[Ingestion adapters<br/>inspect, extract, validate]
  B[OPERA DISP-S1<br/>19 products 2016-2021] --> I
  C[HoustonNet GPS<br/>ENU velocities] --> I
  D[USGS groundwater<br/>and extensometers] --> I
  E[FEMA NFHL<br/>flood zones] --> I
  I --> G{Structural gate<br/>coordinates, unique IDs,<br/>correction flags,<br/>connected components}
  G --> R[Re-reference to stable<br/>GPS stations, ramp removal]
  R --> K[Decision rules<br/>priority + confidence]
  K --> API[Python API<br/>/v1/cells, /v1/data-ledger]
  K --> W[React + MapLibre site]
```

**Engineering decisions**

- **Pairwise is not a rate.** A GUNW pair gives line-of-sight displacement as `phase * wavelength / (4 pi)`. The pipeline never converts that into an annual rate. A rate requires at least two independent loop-closure edges and a reviewed stable reference; the five-pair chain has zero redundant edges, so the system withholds it and says why.
- **Structural integrity gate.** Every compact pair artifact must pass checks for duplicate cell IDs, out-of-bounds coordinates, missing atmospheric correction flags, malformed dates, and dominant-connected-component membership before it can be joined to any context.
- **No double correction.** NISAR GUNW products already carry wet, hydrostatic, and ionospheric corrections, and the artifacts preserve those flags so a correction is never applied twice.
- **Provenance everywhere.** `/v1/data-ledger` serves versioned manifest records with source filenames, checksums, parameters, and limitations.
- **Bug found and fixed in review.** The OPERA water mask is `0 = water, 1 = land`, and an early adapter treated `> 0` as water, so nearly every cell read as 100% water. The fix is in `backend/ingestion/opera.py` with a correction script for derived artifacts. A second fix: NISAR values were never re-referenced, which would have turned a frame-wide ~20 mm offset into false "signals."

**Measured results (provisional, reference unreviewed)**

| Check | Result |
|---|---|
| OPERA cells in the quality-masked Houston artifact | 10,580 at ~1 km |
| OPERA chain used for velocity | 19 products, 2016-07-12 to 2021-05-05 |
| OPERA velocity vs. HoustonNet vertical rate projected to LOS | r = 0.66, median absolute difference 1.7 mm/yr at 105 held-out stations |
| Ramp removal on NISAR pairs | Frame-wide scatter 13 to 43 mm reduced to 3 to 10 mm |
| NISAR 12-day noise vs. expected real motion | About 18 mm vs. about 0.2 mm, so NISAR cannot yet measure this signal |
| Extensometer series joined | All 14 published USGS/HGSD stations |

Future projections are withheld because the held-out back-test does not support them. The README documents what the map **cannot** conclude.

<details>
<summary><b>API surface and reproduce commands</b></summary>

| Method | Route | Purpose |
|---|---|---|
| GET | `/v1/summary` | Label counts, thresholds, disclaimer |
| GET | `/v1/cells/{cell_id}` | One evidence card payload |
| GET | `/v1/data-ledger` | Source manifest records |
| GET | `/v1/opera-temporal-status` | Why a historical rate is withheld |
| GET | `/v1/review-packets/{cell_id}` | Human checks required before a priority is a finding |
| POST | `/v1/analyze-cell` | Analyze a validated cell without saving |
| POST | `/v1/gnss/noise-floor` | Stationary GNSS session scatter |

```bash
python3 -m unittest discover -s tests -v
python3 -m backend
python3 -m backend.ingestion.cli temporal-network-diagnostic out.json pair_*.json
```

</details>

---

## Thermyx

> A BLE smart insole for outdoor workers in Houston heat.

The insole reads foot temperature, pressure, and motion, can heat or cool within safety limits, and feeds an iPhone app plus a two-phone safety demo backend.

```mermaid
flowchart LR
  S[Thermistors<br/>3x FSR 402 at heel,<br/>arch, forefoot] --> F[XIAO ESP32-C3<br/>firmware]
  F -- BLE notify<br/>12 B v1 / 18 B v2 --> B[ThermyxBLEService]
  B --> M[ThermyxReading]
  M --> V[ThermyxViewModel<br/>live screens]
  M --> H[ThermyxHistoryStore]
  H --> D[InsightsDigest<br/>charts]
  V --> A[(Alert relay<br/>Node + SQLite)]
```

- **Single write path.** Readings flow through one pipeline with no cached or interpolated values.
- **Versioned wire protocol.** Protocol v1 is 12 bytes with two thermistors; v2 is 18 bytes with more thermistors and enables the zone heat map.
- **Consent-based alerting.** One-time pairing codes, approval-based watchers that expire after 90 days, and SMS off by default.
- **Demo Mode** with simulated insoles so the app can be evaluated without hardware, plus unit tests and CI.
- **Honest status.** Firmware has not yet been compiled for the board or run on hardware, and the app is documented as not a medical device.

---

## Other builds

- **WallView:** ARKit app for previewing artwork on a real wall using the device camera and photo library.
- **Septris:** ICU sepsis chart-review ranking project that placed 2nd at the Veritas AI Hackathon.
- **Wayfare:** iOS screen-time control app in private development.

---

## Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=swift,python,ts,js,react,vite,nodejs,sqlite,firebase,arduino,git,figma&theme=dark" alt="Skills" />

</div>

| Area | Working knowledge |
|---|---|
| Embedded | ESP32-C3, BLE GATT notifications, thermistors, FSR sensors, versioned binary protocols |
| Mobile | Swift, SwiftUI, ARKit, MVVM, XCTest, XcodeGen |
| Backend | Node, SQLite, Python APIs, REST design, one-time pairing and consent flows |
| Geospatial | InSAR (NISAR GUNW, OPERA DISP-S1), GNSS, HDF5 and NetCDF, EPSG projections, MapLibre |
| Data | NumPy, least-squares fitting, held-out validation, provenance manifests |
| Practice | Unit tests, CI, honest limitation statements, consent-first design |

---

## Working principles

1. State the claim the evidence supports, then list what it does not.
2. Make failure modes loud: withhold the number instead of guessing it.
3. Keep provenance next to every derived value.
4. Treat safety behavior as invariants that tests enforce.
5. Disclose AI assistance in the repo, and verify and own every claim.

---

<div align="center">

**Currently exploring:** climate-resilience data tools and assistive technology grounded in real user needs.

[LinkedIn](https://www.linkedin.com/in/miheer-parasnis-82298b402) · [Email](mailto:miheerparasnis@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14b8a6,50:1d3b8b,100:0b1020&height=110&section=footer" alt="" />

</div>
