<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1020,50:1d3b8b,100:14b8a6&height=190&section=header&text=Miheer%20Parasnis&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=Embedded%20systems%20%C2%B7%20iOS%20%C2%B7%20Applied%20AI%20%C2%B7%20Geospatial%20data&descSize=17&descAlignY=60" alt="Miheer Parasnis" />

<a href="https://github.com/miheerparasnis-max">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=14B8A6&center=true&vCenter=true&width=760&lines=NASA+Space+Apps+2026+winner+%C2%B7+TerraGauge;4x+hackathon+winner+%C2%B7+2nd+of+1%2C000%2B+at+Veritas+AI;BLE+firmware+%E2%86%92+SwiftUI+%E2%86%92+alert+backend;Software+that+refuses+to+overclaim" alt="Typing intro" />
</a>

<br/>

![Houston, TX](https://img.shields.io/badge/Houston%2C%20TX-0b1020?style=flat-square&logo=googlemaps&logoColor=14b8a6)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/miheer-parasnis-82298b402)

<br/>

<table>
  <tr>
    <td align="center"><b>4x</b><br/><sub>hackathon wins</sub></td>
    <td align="center"><b>2nd / 1,000+</b><br/><sub>Veritas AI, 75+ countries</sub></td>
    <td align="center"><b>40,336</b><br/><sub>ICU stays evaluated<br/>(Septris)</sub></td>
    <td align="center"><b>10,580</b><br/><sub>radar cells analyzed<br/>(TerraGauge)</sub></td>
    <td align="center"><b>2</b><br/><sub>iOS apps shipped</sub></td>
  </tr>
</table>

</div>

---

## About

I am a high school builder in Houston working at the boundary between hardware, mobile software, and data systems. My projects start from a concrete problem (outdoor workers in extreme heat, ICU nurses with five chart reviews per shift, land subsidence under a flood-prone city, families rebuilding after a hurricane) and are built around one rule: **the software must state exactly what its evidence supports, and nothing more.**

That rule shows up in the code. TerraGauge withholds a subsidence rate when the radar network has no loop closure. Septris is evaluated against leakage-tested, cross-hospital baselines and labeled research-only. Thermyx's README says it is a supervised prototype, not a medical device.

---

## Awards

| Award | Project | Context |
|---|---|---|
| **Galactic Problem Solver**, NASA Space Apps Challenge 2026 | TerraGauge | Global NASA challenge on Earth and space data |
| **Best Use of Science**, NASA Space Apps 2026, Houston Local Award | TerraGauge | Local award |
| **2nd Place**, Veritas AI International High School Hackathon | Septris | 2nd of 1,000+ projects, 75+ countries (top 0.2%) |
| **2nd Place Overall**, IceHacks 2026 | Septris | 756 registered student participants |
| **2nd Place**, DSH Hacks V2, AI x Healthcare | Upright | 2nd of 285 projects, 1,278 participants, 87 countries (top 0.7%) |
| **Tin Computer Growth Plan**, DSH Hacks V2 | Upright | Sponsor prize |
| **AIME Qualifier** | AMC 10A 109.5, AMC 10B 114 | Mathematical Association of America, 2026 |
| **Congressional Award, Bronze Certificate** | Aug 2026 | The Congressional Award Foundation |
| **Smiti Gandhi Research Star Award** | Feb 2026 | Science and Engineering Fair of Houston |

---

## Selected work

| Project | What it is | Stack | Links |
|---|---|---|---|
| **TerraGauge Houston** | Evidence-first land-motion monitoring from NASA NISAR, OPERA and GPS | Python, React, MapLibre | [Repo](https://github.com/miheerparasnis-max/TerraGauge-Houston) |
| **Thermyx** | BLE smart insole and iOS app for outdoor workers in heat | ESP32-C3, Swift, Node | [Repo](https://github.com/Thermyx/Thermyx) · [Waitlist](https://thermyx.web.app/) |
| **Septris** | ICU sepsis chart-review ranking queue | LightGBM, recurrent neural network | [Live demo](https://septris.vercel.app) |
| **BayouBridge** | Bilingual AI disaster-recovery platform for Houston families | Claude multi-agent workflow, 3D interface | Co-developed with teammates |
| **Upright** | Phone-based fall-risk screening prototype for older adults | Smartphone-native | Devpost submission |
| **WallView** | AR app for previewing wall art at true scale | Swift, ARKit | [![App Store](https://img.shields.io/badge/App_Store-WallView-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/app/id6796581466) · [Repo](https://github.com/miheerparasnis-max/WallView) |
| **Wayfare** | Gamified screen-time control: unlock apps by completing real-world quests | Swift, SwiftUI, Supabase | [Product Hunt](https://www.producthunt.com/products/wayfare-earn-your-screen-time) |

```mermaid
timeline
    title 2026 build log
    Jun to Aug : WallView shipped to the App Store
               : UT Dallas research internship
    Jul to Aug : Wayfare built end to end
    Sep : Thermyx founded
        : Westside FBLA chapter founded
    Oct to Nov : Hemphill Commons civic proposal
    Nov : Septris, Upright, BayouBridge, TerraGauge
        : Veritas AI and IceHacks 2nd place
        : NASA Space Apps awards
    Dec : Sable, mixed-reality aid for CVI
```

---

## TerraGauge Houston

> Which Houston zones should be investigated first for ground motion, and exactly why?

An evidence-first monitoring-priority system. It fuses NASA NISAR line-of-sight radar, historic OPERA Sentinel-1 displacement, HoustonNet GPS, USGS groundwater and extensometer records, and FEMA flood zones into 1 km cells, then ranks them with transparent rules and a confidence label. It won **Galactic Problem Solver** and **Best Use of Science (Houston Local)** at NASA Space Apps 2026.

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
- **Bug found and fixed in review.** The OPERA water mask is `0 = water, 1 = land`, and an early adapter treated `> 0` as water, so nearly every cell read as 100% water. A second fix: NISAR values were never re-referenced, which would have turned a frame-wide ~20 mm offset into false "signals."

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

## Septris

> Nurses do not lack data. They lack time. Who should they check first?

An AI review queue that ranks ICU beds by sepsis risk so that a nurse with only five in-depth chart reviews per shift looks at the right patients. **2nd place at the Veritas AI International High School Hackathon (1,000+ projects, 75+ countries) and 2nd place overall at IceHacks 2026.**

```mermaid
flowchart LR
  H[Hourly ICU stay data] --> L[LightGBM model]
  H --> N[Recurrent neural network<br/>reads the stay hour by hour]
  L --> B[Blended risk score]
  N --> B
  B --> Q[Ranked bed queue]
  Q --> R[Top 5 charts reviewed per shift]
```

- **Budgeted decision framing.** The evaluation is a simulated 20-bed ICU with a fixed review budget, compared against random review, SIRS, and a NEWS-inspired baseline.
- **Honest evaluation.** Pre-registered, leakage-tested, cross-hospital evaluation on 40,336 real, de-identified ICU stays.
- **Result.** About 2x as many sepsis cases flagged 6 to 12 hours before onset as random review, using the same 5 reviews.
- **Safety scope.** Retrospective research prototype only, not deployed and not medical advice.

---

## Thermyx

> A BLE smart insole for outdoor workers in Houston heat.

The insole reads foot temperature, pressure, and motion, can heat or cool within safety limits, and feeds an iPhone app plus a two-phone safety demo backend. Submitted to the **Congressional App Challenge 2026 (Texas District 07)**.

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

## BayouBridge

> Helping Houston families and caseworkers turn hurricane and flood paperwork into next steps.

- **Multi-agent workflow** built with Claude, with evidence-linked document extraction and deterministic rules that surface possible assistance pathways.
- **Bilingual** English and Spanish throughout.
- **Human in the loop.** Approval safeguards keep every high-stakes submission under explicit human control.
- **79 automated tests** covering the core workflows, plus an interactive 3D interface.

---

## Shipped apps

<table>
  <tr>
    <td width="50%" valign="top">

### WallView
AR app that previews wall art at true scale before installation.

- Swift, ARKit, spatial-measurement system
- 100+ first-time downloads and 4,500+ impressions
- Designed during a State Farm-supported research internship at the University of Texas at Dallas

[![App Store](https://img.shields.io/badge/App_Store-Download-0D96F6?style=for-the-badge&logo=appstore&logoColor=white)](https://apps.apple.com/app/id6796581466)

</td>
    <td width="50%" valign="top">

### Wayfare
Locks distracting apps by default. You unlock them by completing a real-world quest, and a companion creature grows with the habit.

- Swift, SwiftUI, Supabase
- 176-quest content system, onboarding, app-blocking mechanics
- 2,000+ impressions and 50+ first-time downloads

[![Product Hunt](https://img.shields.io/badge/Product_Hunt-Wayfare-DA552F?style=for-the-badge&logo=producthunt&logoColor=white)](https://www.producthunt.com/products/wayfare-earn-your-screen-time)

</td>
  </tr>
</table>

---

## Finance and policy work

- **Alpha Pack Capital** (Wharton Global High School Investment Competition entry). Led equity research for a goals-based $300K portfolio, 70/30 equities and Treasuries. Screened 56 companies with a revenue-weighted Client Alignment Index (54 for holdings vs. 33 for rejected names). Built a Python Monte Carlo engine with 10,000 bootstrapped paths over 2007 to 2026, showing a 93.7% probability of funding ten $50K payouts.
- **Starbucks (SBUX) short thesis** (Capital Investments at Berkeley Stock Pitch Competition). $88 price target, 17% downside. Consensus requires a 20.9% EBITDA margin, above the company's historical peak, and the reverse DCF shows the $106 price implies 4.6% perpetual growth. Built a 10-year DCF, reverse DCF, trading comps, precedent transactions, and an EBITDA bridge from FactSet and SEC data.
- **77077 Youth Safety Compact.** Policy case brief for a youth overdose-prevention network starting at Westside High School and designed to scale across Houston's Energy Corridor, using Harris County and CDC data.
- **The Hemphill Commons: The Inform.** Led the product mockup for a source-linked local-news platform after a Texas county newspaper closed, with a three-year nonprofit implementation plan (civic-innovation prototype, not launched).

---

## Leadership and experience

| Role | Organization | Focus |
|---|---|---|
| Co-Founder and Technical Lead | **Sable** | Mixed-reality system that reduces visual clutter for people with cerebral visual impairment, using depth-based spatial masking and real-time stabilization |
| Co-Founder and CEO | **Thermyx** | Smart insole for heat-risk awareness; product strategy, sensor integration, mobile app |
| Founder and Executive Director | **Build Forward** | Student-led civic technology organization and fellowship |
| Researcher | **AI Youth Global Organization** | Sheaf neural networks and physics-informed machine learning, Materials Science Team |
| AI Scholar | **Veritas AI** | Merit scholarship after the hackathon, machine learning and computer vision |
| Fellow | **Civics Unplugged** | 16-week civic-innovation program |
| Founder and President | **FBLA, Westside High School** | Entrepreneurship and finance pathways at a 2,500+ student school |
| Ambassador | **USA AI Olympiad** | Founded Westside's chapter |
| Teen Volunteer, Juror and Attorney | **City of Houston Teen Court** | Real juvenile cases alongside Municipal Court judges |
| Goalkeeper | **MLS NEXT, Houston Rangers FC U16** | Qualified for the 2026 MLS NEXT Fest Generation adidas Cup Qualifiers |

---

## Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=swift,python,ts,js,react,vite,nodejs,sqlite,supabase,vercel,arduino,git,figma&theme=dark" alt="Skills" />

</div>

| Area | Working knowledge |
|---|---|
| Embedded | ESP32-C3, BLE GATT notifications, thermistors, FSR sensors, versioned binary protocols |
| Mobile | Swift, SwiftUI, ARKit, MVVM, XCTest, XcodeGen, App Store release |
| Backend | Node, SQLite, Supabase, Python APIs, REST design, consent flows |
| Machine learning | LightGBM, recurrent neural networks, ranking under a review budget, leakage-tested evaluation, Claude multi-agent workflows |
| Geospatial | InSAR (NISAR GUNW, OPERA DISP-S1), GNSS, HDF5 and NetCDF, EPSG projections, MapLibre |
| Finance | DCF and reverse DCF, comps, Monte Carlo portfolio simulation, FactSet and SEC filings |

---

## Working principles

1. State the claim the evidence supports, then list what it does not.
2. Make failure modes loud: withhold the number instead of guessing it.
3. Keep provenance next to every derived value.
4. Treat safety behavior as invariants that tests enforce.
5. Keep a human in the loop on high-stakes decisions.
6. Disclose AI assistance in the repo, and verify and own every claim.

---

<div align="center">

**Currently exploring:** assistive mixed reality for cerebral visual impairment, climate-resilience data tools, and physics-informed machine learning.

[LinkedIn](https://www.linkedin.com/in/miheer-parasnis-82298b402) · [Email](mailto:miheerparasnis@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14b8a6,50:1d3b8b,100:0b1020&height=110&section=footer" alt="" />

</div>
