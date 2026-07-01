# DATA_SOURCES.md

# SignalScope - Data Sources

## Overview

SignalScope is a data-driven connectivity intelligence platform. Every recommendation is backed by measurable data collected from trusted sources rather than assumptions.

The platform combines multiple categories of data to understand:

* Network infrastructure
* Real-world performance
* Geographic conditions
* User requirements
* Community observations
* Device measurements

Every recommendation should be:

* Explainable
* Transparent
* Traceable
* Continuously improving

---

# Design Philosophy

SignalScope follows one simple principle:

> **Every recommendation should answer "Why?"**

Instead of saying:

> Airtel is recommended.

SignalScope explains:

> Airtel is recommended because:
>
> * It has the lowest average latency in your area.
> * It experiences fewer reported outages.
> * There are three nearby LTE/5G towers.
> * Historical speed tests show consistent upload performance.
> * Your selected priorities emphasize Remote Work and Gaming.

Every statement should be backed by one or more trusted datasets.

---

# Data Architecture

```
External Sources
        │
        ▼
Data Collection
        │
        ▼
Validation & Cleaning
        │
        ▼
Normalization
        │
        ▼
Derived Intelligence
        │
        ▼
Recommendation Engine
        │
        ▼
AI Explanations
```

---

# Data Source Categories

SignalScope groups every dataset into one of the following categories.

| Layer | Category                | Purpose                          |
| ----- | ----------------------- | -------------------------------- |
| 1     | Regulatory Data         | Official telecom information     |
| 2     | Infrastructure Data     | Towers and radio infrastructure  |
| 3     | Geographic Intelligence | Terrain and physical environment |
| 4     | Network Performance     | Speed and latency                |
| 5     | Device Measurements     | Live network information         |
| 6     | Environmental Context   | Weather and external factors     |
| 7     | Crowd Intelligence      | Community observations           |
| 8     | User Intelligence       | User goals and preferences       |
| 9     | Derived Intelligence    | Internal scoring models          |
| 10    | Predictive Intelligence | Forecasts and future insights    |

---

# Layer 1 — Regulatory Data

## Purpose

Official information published by governments and regulators.

This data forms the highest-confidence foundation of the recommendation engine.

---

## Department of Telecommunications (DoT)

Purpose

National telecom infrastructure and subscriber statistics.

Potential Data

* Telecom Circles
* BTS Count
* Subscriber Count
* Broadband Subscribers
* Mobile Subscribers
* Infrastructure Growth
* Spectrum Information

Used By

* Infrastructure Analytics
* Regional Comparisons
* Historical Trends

Reliability

★★★★★

Expected Refresh

Quarterly / Annual

---

## TRAI

Purpose

Telecom Quality of Service and operator performance.

Potential Data

* QoS Reports
* Call Drop Statistics
* Broadband Reports
* Mobile Internet Reports
* Performance Benchmarks
* Drive Test Reports
* Coverage Publications

Used By

* Reliability Score
* Operator Ranking
* Historical Performance

Reliability

★★★★★

Expected Refresh

Monthly / Quarterly

---

## data.gov.in

Purpose

Government Open Data Platform.

Potential Data

* Administrative Boundaries
* GIS Layers
* Population
* Infrastructure
* Demographic Information

Used By

* Geographic Analysis
* Population-Aware Recommendations

Reliability

★★★★★

---

# Layer 2 — Infrastructure Data

## Purpose

Understanding the physical telecom infrastructure.

---

## OpenCellID

Provides

* Cell Towers
* Cell IDs
* MCC
* MNC
* LAC
* TAC
* Radio Technology
* Tower Coordinates

Used By

* Tower Map
* Coverage Estimation
* Nearby Tower Search

Reliability

★★★★☆

Limitations

Community maintained.

Some towers may become outdated.

---

## CellMapper

Provides

* Tower Locations
* Frequency Bands
* Sector Information
* 4G Deployment
* 5G Deployment

Used By

* Tower Verification
* Band Analysis
* Coverage Visualization

Reliability

★★★★☆

---

## Operator Coverage Maps

Potential Providers

* Airtel
* Jio
* Vi
* BSNL

Provides

* Coverage Areas
* 5G Availability
* Fiber Availability

Used By

* Official Coverage Validation

Reliability

★★★★★

---

# Layer 3 — Geographic Intelligence

## Purpose

Understanding why coverage differs between locations.

Signal quality depends heavily on geography.

---

## OpenStreetMap

Provides

* Roads
* Buildings
* Land Use
* Water Bodies
* Railway
* Administrative Areas

Used By

* Indoor Estimation
* Navigation
* Coverage Analysis

Reliability

★★★★★

---

## SRTM Digital Elevation Model

Provides

* Elevation
* Terrain

Used By

* Signal Propagation
* Line-of-Sight Estimation

Reliability

★★★★★

---

## Copernicus DEM

Provides

* High Resolution Elevation

Used By

* Advanced Terrain Analysis

Reliability

★★★★★

---

## Building Footprints

Potential Sources

* OpenStreetMap
* Microsoft Building Footprints

Used By

* Indoor Coverage Estimation
* Signal Obstruction

Reliability

★★★★☆

---

## Population Density

Potential Sources

* Census
* WorldPop
* GHSL

Used By

* Congestion Estimation
* Tower Demand Analysis

Reliability

★★★★★

---

# Layer 4 — Network Performance

## Purpose

Measure how networks actually perform.

---

## Measurement Lab (M-Lab)

Provides

* Download Speed
* Upload Speed
* Latency

Advantages

Open Data

Historical Records

Research Quality

Reliability

★★★★★

---

## Ookla Open Data

Provides

* Download Speed
* Upload Speed
* Latency
* Performance Tiles
* Test Density

Used By

* Regional Ranking
* Heatmaps
* Historical Trends

Reliability

★★★★☆

---

## Cloudflare Radar

Provides

* Internet Outages
* Traffic Trends
* Network Health

Used By

* Outage Detection
* Regional Monitoring

Reliability

★★★★★

---

## RIPE Atlas

Provides

* Latency
* Routing
* Reachability
* Network Measurements

Used By

* Advanced Diagnostics

Reliability

★★★★★

---

# Layer 5 — Device Measurements

## Purpose

Real-time measurements collected directly from the user's device.

Collected only with user permission.

---

## Cellular Measurements

Examples

* RSSI
* RSRP
* RSRQ
* SINR
* CQI
* ASU
* Band
* Cell ID
* PCI
* EARFCN
* NRARFCN
* Network Type
* Carrier Aggregation

Used By

* Live Diagnostics
* Signal Analyzer
* Recommendation Engine

Reliability

★★★★★

---

## WiFi Measurements

Examples

* RSSI
* Link Speed
* Frequency
* Channel
* Channel Width
* Security Type
* Signal Quality

Used By

* WiFi Analyzer

Reliability

★★★★★

---

## Speed Test

Measures

* Download
* Upload
* Latency
* Packet Loss
* Jitter
* DNS Lookup
* Connection Time

Reliability

★★★★★

---

# Layer 6 — Environmental Context

## Purpose

External conditions affecting network performance.

---

Potential Sources

* Open-Meteo
* IMD
* NOAA

Examples

* Rain
* Temperature
* Humidity
* Wind
* Storms

Future Uses

* Weather Impact Analysis
* Signal Prediction

Reliability

★★★★☆

---

# Layer 7 — Crowd Intelligence

## Purpose

Community-driven observations.

Examples

* Slow Internet
* Indoor Weak Signal
* Call Drops
* Congestion
* Temporary Outage
* Excellent Coverage

Each Report Includes

* Location
* Timestamp
* Operator
* Evidence
* Community Votes

Used By

* Community Layer
* Outage Detection
* Recommendation Confidence

Reliability

★★★☆☆

Crowdsourced information is always validated using objective data whenever possible.

---

# Layer 8 — User Intelligence

## Purpose

Understanding user intent.

Examples

* Selected Goals
* Priority Ranking
* Saved Networks
* Previous Recommendations
* Historical Speed Tests

Used By

* Personalization
* Recommendation Engine

Reliability

★★★★★

Privacy

User-specific information remains private unless explicitly shared.

---

# Layer 9 — Derived Intelligence

## Purpose

Metrics calculated internally by SignalScope.

Examples

* Coverage Score
* Reliability Score
* Responsiveness Score
* Throughput Score
* Indoor Coverage Score
* Travel Score
* Gaming Score
* Remote Work Score
* Overall Network Score
* Confidence Score

Derived from

Multiple trusted datasets.

These values are never manually assigned.

---

# Layer 10 — Predictive Intelligence

## Purpose

Forecast future network behavior.

Future Features

* Peak Hour Congestion
* Weekend Performance
* Festival Load
* Rain Impact
* Tower Failure Prediction
* Best Time to Use Network
* Performance Trends

These predictions improve as more historical data becomes available.

---

# Data Reliability Levels

| Source                  | Reliability |
| ----------------------- | ----------- |
| Government Publications | ★★★★★       |
| Regulatory Reports      | ★★★★★       |
| Device Measurements     | ★★★★★       |
| Operator Publications   | ★★★★★       |
| M-Lab                   | ★★★★★       |
| RIPE Atlas              | ★★★★★       |
| OpenStreetMap           | ★★★★★       |
| OpenCellID              | ★★★★☆       |
| CellMapper              | ★★★★☆       |
| Ookla Open Data         | ★★★★☆       |
| Weather Data            | ★★★★☆       |
| Community Reports       | ★★★☆☆       |
| AI Generated Insights   | ★★☆☆☆       |

---

# Confidence Model

Every recommendation should include a confidence score.

Confidence depends on:

* Number of available data sources
* Data freshness
* Geographic coverage
* Historical consistency
* Source reliability
* Agreement between independent datasets

Example

```
Confidence Score

96%

Based On

✓ TRAI QoS Reports
✓ OpenCellID Tower Data
✓ 421 Historical Speed Tests
✓ Live Device Measurements
✓ 18 Community Reports
```

---

# Data Governance Principles

## Transparency

Users should always know where recommendations come from.

---

## Privacy

Personally identifiable information is never collected or shared without explicit user consent.

---

## Explainability

Every recommendation should be understandable by non-technical users.

---

## Accuracy

Official and measured data always takes priority over estimated or crowdsourced data.

---

## Continuous Improvement

The recommendation engine should become more accurate as additional trusted datasets become available.

---

# Future Data Sources

The following integrations are planned for future versions.

## Government

* PM GatiShakti GIS
* State GIS Portals
* Additional DoT Publications

## Infrastructure

* Additional OpenCellID datasets
* Open aerial imagery
* Fiber availability datasets

## Performance

* OpenSignal benchmarking
* RootMetrics benchmarking
* Additional public internet measurement projects

## Geography

* Satellite imagery
* Land cover classification
* Vegetation datasets

## Context

* Power outage feeds
* Disaster alerts
* Public transportation corridors
* Major event calendars

---

# Guiding Principle

> **The quality of SignalScope is determined by the quality of its data.**

Every recommendation should be reproducible, explainable, and backed by trusted evidence rather than assumptions or opaque algorithms.
