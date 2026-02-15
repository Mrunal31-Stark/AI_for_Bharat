# Bharat Signal Engine - System Design

## 1. High-Level Architecture

The system follows a modular, event-driven microservices architecture.

**Components:**
- Signal Ingestion Layer
- Signal Processing Layer
- Knowledge Graph Engine
- Forecasting Engine
- Simulation Engine
- API Layer
- Dashboard Layer

---

## 2. Architecture Diagram (Conceptual)

```
Data Sources
    ↓
Signal Ingestion Services
    ↓
Streaming Layer
    ↓
Feature Store
    ↓
Forecasting Engine
    ↓
API Gateway
    ↓
Dashboard UI

Parallel:
Signal Processing → Knowledge Graph → Forecast Engine
```

---

## 3. Signal Ingestion Layer

**Microservices:**
- Weather Service
- Social Media Scraper
- Festival Calendar Service
- Mandi Data Service
- Trends Data Service

**Technology:**
- FastAPI
- Kafka (event streaming)
- Scheduled batch collectors

**Output:**
Structured event streams per district

---

## 4. Signal Processing Layer

### 4.1 NLP Module
- Indic language transformer models
- Entity extraction
- Sentiment scoring
- Topic modeling
- Trend velocity calculation

### 4.2 Anomaly Detection
- Rolling z-score detection
- Seasonal decomposition
- Change point detection

**Output:**
District-signal feature vectors

---

## 5. Knowledge Graph Engine

**Graph Database:**
- **Nodes:**
  - District
  - Product Category
  - Festival
  - Weather Event
  - Crop
- **Edges:**
  - Influence strength
  - Lag duration
  - Elasticity factor

**Model:**
- Graph Neural Network (GNN)
- Influence propagation modeling

**Purpose:**
Capture structured relationships affecting demand.

---

## 6. Forecasting Engine

**Model:**
- Temporal Fusion Transformer (TFT)
  OR
- LSTM with attention mechanism

**Inputs:**
- Historical sales
- Multi-signal feature vectors
- Graph embeddings

**Outputs:**
- Demand spike probability
- Expected uplift
- Confidence interval

---

## 7. Simulation Engine

**Approach:**
- Structural Causal Modeling
- Counterfactual inference

**User Inputs:**
- Price adjustment %
- Promotion campaign flag
- Stock allocation shift

**Output:**
- Predicted impact on demand

---

## 8. Data Storage

- **PostgreSQL** (structured data)
- **Neo4j** (knowledge graph)
- **Redis** (caching)
- **Object storage** for logs

---

## 9. API Layer

**Endpoints:**
- `/forecast`
- `/district-signals`
- `/simulation`
- `/trend-analysis`

**Authentication:**
- JWT-based auth
- Role-based access

---

## 10. Frontend

**Framework:**
- React

**Features:**
- District heatmap visualization
- Forecast charts
- Signal breakdown panels

---

## 11. Scalability Strategy

- Horizontal scaling via container orchestration
- Partition by district
- Streaming backpressure handling
- Model retraining pipelines

---

## 12. Monitoring

- Model drift detection
- Signal anomaly alerts
- Forecast error tracking
- System health dashboard

---

## 13. Deployment

- Cloud-native deployment
- Containerized microservices
- CI/CD pipeline
- Auto-scaling configuration

