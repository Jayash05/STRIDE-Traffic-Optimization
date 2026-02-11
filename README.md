# STRIDE-Traffic-Optimization
An intelligent dynamic routing engine using Ant Colony Optimization (ACO), LSTM, and Graph Neural Networks (GNN). Achieves >30% efficiency gain over Dijkstra by predicting and avoiding urban congestion.

## 📂 Data Access
The traffic dataset (`ForExport.csv`) is hosted externally due to size limits.

**[Download the Data Here](https://drive.google.com/file/d/1P8JTD0iP9RWV5hldwNog0EZhCQuFqrqc/view?usp=sharing)**

1. Download the file.
2. Place it in the same folder as the notebook.
3. Rename it to `traffic_data.csv`.


## 🚀 Key Features
- **Predictive Traffic Modeling:** LSTM model forecasts congestion windows based on historical data.
- **Dynamic Routing Agent:** A modified Ant Colony Optimization (ACO) algorithm with Q-Learning (Reinforcement Learning).
- **Vehicle-Specific Profiles:** Custom routing logic for Ambulances (speed priority), Trucks (turn minimization), and Bikes (agile shortcuts).
- **Self-Correcting Code:** The system automatically switches to synthetic data generation if real traffic files are missing.


## 📊 Benchmark Results

### 1. Efficiency Comparison (Liverpool Dataset)
We compared STRIDE against standard algorithms on urban routes.

| Metric | Traditional Dijkstra | STRIDE (Our AI) | Improvement |
| :--- | :--- | :--- | :--- |
| **Avg Travel Time** | 18.12 min | ~10.58 min | **~42% Faster** 🚀 |
| **Avg Speed** | ~9.62 km/h | ~23.92 km/h | **2.5x Speedup** |
| **Routing Strategy** | Static Distance | Dynamic Traffic | Adaptive |

> *STRIDE successfully avoids major congestion bottlenecks that trap standard GPS algorithms, opting for slightly longer but significantly faster routes.*

### 2. Multi-Vehicle Analysis 🚑
STRIDE adapts its routing logic based on vehicle constraints (e.g., turn radius, emergency status).

| Vehicle Profile | Time (min) | Dist (km) | Strategy | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Bike** 🚲 | **22.4** | **6.68** | Shortest | Agile, ignores traffic, takes narrow shortcuts. |
| **Police** 🚓 | 25.7 | 8.33 | Aggressive | High turns (143), prioritizes raw speed over comfort. |
| **Bus** 🚌 | 27.8 | 10.50 | Balanced | Low turns (62) for passenger comfort, uses main roads. |
| **Truck** 🚛 | 43.4 | 13.26 | Highway | Huge detour to avoid sharp turns and residential areas. |

are some examples.


## 🧠 Technical Architecture

STRIDE operates on a 4-layer intelligence pipeline:

### 1. Temporal Prediction (LSTM) ⏳
* **Input:** Historical traffic speeds for major city corridors.
* **Model:** Multi-layer **Long Short-Term Memory (LSTM)** network.
* **Output:** Predicted traffic speed for the next 15-30 minute window.

### 2. Spatial Context (GAT) 🕸️
* **Input:** The road network graph (nodes & edges).
* **Model:** **Graph Attention Network (GAT)**.
* **Logic:** Learns spatial dependencies—e.g., "If Main St is jammed, 5th Ave will likely jam soon."

### 3. Road Importance (GraphSAGE) 🌟
* **Model:** **GraphSAGE** (Sample and Aggregate).
* **Role:** Identifies critical infrastructure (bridges, highways) vs. residential streets to guide heavy vehicles.

### 4. The Routing Agent (ACO) 🐜
* **Algorithm:** **Ant Colony Optimization (ACO)** with Q-Learning.
* **Behavior:** Agents explore the graph probabilistically. Pheromones are deposited on paths that are fast and clear, while heuristics guide agents away from predicted congestion.

