# ML--Public-Transportation-Delay-Analysis
# NYC MTA Bus Bunching Predictor

**Predicting when New York City buses are likely to arrive too close together (bunching)**

<p align="center">
  <img src="download (4)" alt="NYC Bus" width="600"/>
  <br/>
  <em>Waiting for the next bus... or the one right behind it?</em>
</p>

## What is this project?

This project uses historical MTA bus position data to **predict bus bunching** — the common situation where two or more buses on the same route arrive at a stop almost at the same time, leaving long gaps for the next ones.

The result is a simple web app where you can select:
- a bus route (B67, M15, Q44, etc.)
- direction
- time of day
- current distance from the next stop

→ and get an instant prediction:  
**"High / Medium / Low risk that the next bus will bunch with the previous one"**  
(with a percentage and visual indicator)

## Why does bunching matter?

- Passengers wait forever → then three buses come at once
- Wastes time and frustrates riders
- Makes the system feel unreliable
- Very common on high-frequency NYC routes

Predicting it in advance could help riders plan better and help the MTA understand which lines/times need attention.

## Dataset

- **Source**: [New York City Bus Data on Kaggle](https://www.kaggle.com/datasets/stoney71/new-york-city-transport-statistics)  
  (derived from MTA SIRI real-time vehicle monitoring feeds)
- **Size**: ~6.5 million position reports after cleaning
- **Time span**: mainly late 2017 – early 2026
- **Key fields used**:
  - `RecordedAtTime` – when the bus reported its position
  - `PublishedLineName` – route (B67, Bx7, M15…)
  - `DirectionRef` – 0 or 1 (inbound/outbound)
  - `NextStopPointName` – name of the next stop
  - `DistanceFromStop` – meters from next stop

## How bunching is calculated

We group position reports by:
- route + direction + stop name

Then compute **headway** = time difference (seconds) between consecutive buses at the same stop.

- **Bunched** = headway < 60 seconds  
- **Large gap** = headway > 600 seconds (10 minutes)

## Model & Features

**Model**: Random Forest Classifier  
**Target**: `is_bunched` (1 = yes, headway < 60 s)

**Main features**:
- Hour of day
- Day of week
- Weekend flag
- Rush hour flag (7–9 AM & 4–6 PM)
- Encoded route name
- Encoded direction
- Distance from next stop (meters)

**Typical performance** (on held-out data):
- Accuracy: ~76–85% (varies by route density)
- ROC AUC: ~0.80–0.88
- Most important features: route, hour, distance from stop

## Project files
