# KrishiRakshak AI  
## System Architecture & Technical Design

---

## 1. System Overview

KrishiRakshak AI is a climate-aware, fiscally optimized decision intelligence platform for horticulture market stabilization.

The system integrates:

1. Time-series crash prediction model
2. Climate anomaly signals
3. Economic simulation engine
4. Budget-constrained optimization
5. Storage-constrained allocation

It converts mandi and climate data into actionable procurement recommendations.

---

## 2. Data Sources

### 2.1 Market Data
- District-level modal price
- Arrival quantity (Metric Tonnes)
- Converted to Quintals for economic modeling

Source: Agmarknet historical mandi data

### 2.2 Climate Data
- Daily precipitation (PRECTOTCORR)
- 30-day rainfall anomaly
- 365-day baseline comparison

Source: NASA POWER API

---

## 3. Feature Engineering

Total Features: 11

### Price Momentum
- 1-day return
- 3-day return
- 7-day return

### Trend Indicators
- 7-day moving average
- 14-day rolling volatility

### Supply Pressure
- 3-day arrival percentage change
- 7-day arrival mean
- Arrival spike (90th percentile indicator)

### Temporal Feature
- Month of year

### Spatial Feature
- Encoded district ID

### Climate Feature
- 30-day rainfall anomaly vs 365-day baseline

---

## 4. Modeling Approach

Model Type:
- XGBoost Classifier
- TimeSeriesSplit validation
- Probability calibration

Target Variable:
- Binary indicator of 7-day forward price crash

Validation Strategy:
- Rolling time-series cross-validation
- Leakage prevention ensured

Performance:
- Time-Series AUC ≈ 0.90+

---

## 5. Economic Simulation Engine

For each district:

1. Estimate expected price drop
2. Compute farmer income loss
3. Simulate procurement quantity
4. Calculate:
   - Fiscal distortion loss
   - Storage cost
5. Compute:

Net Benefit = Expected Farmer Loss − Total Fiscal Cost

---

## 6. Optimization Layer

### Budget-Constrained Allocation
- Rank districts by net benefit
- Allocate until budget exhausted

### Storage-Constrained Allocation
- Allocate procurement until storage capacity exhausted

Ensures realistic governance constraints.

---

## 7. System Flow

Mandi Data + Climate Data  
        ↓  
Feature Engineering  
        ↓  
Crash Probability Model  
        ↓  
Economic Simulation  
        ↓  
Budget & Storage Optimization  
        ↓  
Policy Recommendation Dashboard

---

## 8. Deployment Architecture

Frontend:
- Streamlit dashboard

Backend:
- Trained XGBoost model
- Climate API integration
- Feature builder module

Cloud Ready:
- AWS EC2 compatible
- Modular API-ready architecture

---

## 9. Scalability Roadmap

Future Enhancements:

- Multi-crop support
- Weather forecast integration
- Yield prediction models
- Cold-chain routing optimization
- National-level expansion

---

KrishiRakshak AI transforms horticulture stabilization from reactive crisis response to predictive economic protection.
