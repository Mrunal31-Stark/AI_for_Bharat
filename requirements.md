# Bharat Signal Engine

AI-Powered Micro-Market Intelligence Platform for Indian Retail

## 1. Overview

Bharat Signal Engine is an AI-powered platform that predicts district-level demand shifts in India by analyzing multi-source signals including weather, festivals, multilingual social chatter, crop cycles, and transaction trends.

The platform enables FMCG brands, distributors, and retailers to anticipate demand spikes before they occur and optimize inventory allocation and pricing decisions.

---

## 2. Problem Statement

Traditional forecasting systems rely heavily on historical sales data and fail in India's hyperlocal, culturally-driven retail ecosystem.

Challenges:
- Highly regional demand patterns
- Informal retail dominance
- Festival-driven consumption spikes
- Weather and agricultural dependency
- Multilingual social signals
- Lack of micro-market intelligence

---

## 3. Objectives

- Predict demand spikes at district level (T+3 to T+14 days)
- Detect emerging product trends from regional signals
- Provide probabilistic demand forecasts with confidence intervals
- Offer explainable insights behind each forecast
- Enable scenario-based business simulations

---

## 4. Target Users

### Primary Users
- FMCG Demand Planning Teams
- Regional Distributors
- Quick Commerce Operators
- D2C Brands expanding into Tier 2/3 markets

### Secondary Users
- Retail Analytics Teams
- Pricing Strategy Teams

---

## 5. Functional Requirements

### 5.1 Signal Ingestion
- Collect district-level weather data
- Ingest festival & local event calendars
- Scrape public multilingual social chatter
- Collect mandi price data
- Ingest optional POS / distributor inventory data
- Integrate Google Trends (regional)

### 5.2 NLP & Signal Processing
- Perform multilingual sentiment analysis
- Extract product-related entities
- Detect anomaly trends in topic frequency
- Measure momentum of demand-related conversations

### 5.3 Knowledge Graph
- Build district-level retail knowledge graph
- Store relationships between products, events, regions
- Maintain influence weights and lag correlations

### 5.4 Demand Forecasting
- Multi-signal time-series forecasting
- Output:
  - Demand spike probability
  - Expected uplift %
  - Confidence score
- Forecast horizon: 3–14 days

### 5.5 Explainability
- Provide reason breakdown for each prediction
- Display top contributing signals

### 5.6 Scenario Simulation
- Allow user-defined price changes
- Allow promotion simulation
- Generate counterfactual demand prediction

### 5.7 Dashboard
- District heatmap
- Product category filter
- Signal contribution panel
- Forecast trend chart
- Risk alert system

---

## 6. Non-Functional Requirements

- Scalable to 500+ districts
- Real-time signal processing (near real-time)
- Modular microservice architecture
- API-first design
- 99% service availability
- Secure data storage and role-based access

---

## 7. Success Metrics

- Forecast accuracy improvement over baseline (≥15%)
- Reduction in stock-out events
- Revenue uplift from pre-stock allocation
- User adoption rate
- Forecast confidence calibration score

---

## 8. Constraints

- Limited availability of clean informal retail data
- Multilingual NLP complexity
- Real-time streaming infra cost
- Data privacy regulations

---

## 9. Future Enhancements

- UPI velocity integration
- Supply chain risk detection
- Credit risk prediction for distributors
- Automated stock allocation engine
