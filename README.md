<div align="center">

  <h1>OBD-Cortex</h1>
  <p><strong>The Cognitive Automotive Diagnostics Engine</strong></p>
  <p><em>"Giving your vehicle a voice through Hybrid RAG Artificial Intelligence."</em></p>

  <p>
    <a href="https://www.python.org/">
      <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
    </a>
    <a href="https://fastapi.tiangolo.com/">
      <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
    </a>
    <a href="https://www.mongodb.com/">
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
    </a>
    <a href="https://flet.dev/">
      <img src="https://img.shields.io/badge/Flet-Mobile-00B0FF?style=for-the-badge&logo=flutter&logoColor=white" alt="Flet">
    </a>
  </p>
</div>

<br />

## ◼ SYNOPSIS

**OBD-Cortex** is an intelligent IoT platform that bridges the gap between raw vehicle data and human understanding.

Standard OBD-II scanners only provide cryptic error codes (e.g., `P0171`). OBD-Cortex utilizes a **Hybrid Retrieval-Augmented Generation (RAG)** architecture to fuse real-time vehicle telemetry with thousands of pages of static repair manuals. The result is a context-aware AI mechanic that doesn't just tell you *what* is wrong, but *why*—based on the exact speed, RPM, and temperature at the moment of failure.

---

## ◼ SYSTEM ARCHITECTURE

The architecture follows a decoupled **"Write-Direct, Read-Via-API"** pattern to ensure low-latency telemetry logging independent of the user interface.

```mermaid
graph LR
    %% --- NODE STYLES ---
    classDef hardware fill:#2d3436,stroke:#dfe6e9,stroke-width:2px,color:#fff
    classDef db fill:#00b894,stroke:#55efc4,stroke-width:2px,color:#fff
    classDef logic fill:#0984e3,stroke:#74b9ff,stroke-width:2px,color:#fff
    classDef ai fill:#6c5ce7,stroke:#a29bfe,stroke-width:2px,color:#fff
    classDef user fill:#fab1a0,stroke:#ff7675,stroke-width:2px,color:#2d3436

    %% --- 1. THE EDGE (VEHICLE) ---
    subgraph EDGE [ 🚗 The Physical Edge ]
        direction TB
        ECU[("🚙 ECU")]:::hardware
        RPI[/"Raspberry Pi 4\n(car_logger.py)"/]:::hardware
        ECU == "CAN Bus (ISO 15765-4)" ==> RPI
    end

    %% --- 2. THE CLOUD (DATA & LOGIC) ---
    subgraph CLOUD [ ☁️ Cloud Infrastructure ]
        direction TB
        
        %% Database Cluster
        subgraph ATLAS [MongoDB Atlas]
            direction TB
            TELEMETRY[("Stream B:\nLive Telemetry")]:::db
            VECTORS[("Stream A:\nManual Vectors")]:::db
        end

        %% Backend Logic
        API["FastAPI Brain\n(server.py)"]:::logic
        GEMINI(("✨ Google\nGemini 1.5")):::ai
        
        %% Data Flows
        RPI -- "4G LTE (Write Only)" --> TELEMETRY
        
        API <-->|"1. Fetch Context"| TELEMETRY
        API <-->|"2. Vector Search"| VECTORS
        API <-->|"3. Reason & Generate"| GEMINI
    end

    %% --- 3. THE CLIENT (USER) ---
    subgraph CLIENT [ 📱 User Interface ]
        direction TB
        APP["Flet Mobile App\n(Python)"]:::user
        DRIVER((👤 Driver)):::user
        
        DRIVER --> APP
        APP <-->|"HTTPS / JSON"| API
    end

    %% --- INGESTION ---
    PDF[("📄 PDF Manuals")] -.->|"ingestor.py"| VECTORS

```

### 1. `[HARDWARE]` The Edge Node

> **Repository:** [`Embedded-Automotive-Edge`](https://www.google.com/search?q=https://github.com/YOUR_USERNAME/Embedded-Automotive-Edge)

* **Function:** A headless IoT gateway that polls the vehicle ECU for PIDs (RPM, Speed, Temp, DTCs).
* **Key Feature:** Writes directly to the cloud database via 4G, ensuring data capture continues even if the user app is closed.

### 2. `[BACKEND]` The Neural Core

> **Repository:** [`Hybrid-Automotive-RAG`](https://www.google.com/search?q=https://github.com/YOUR_USERNAME/Hybrid-Automotive-RAG)

* **Function:** The orchestration layer hosted on Render/AWS.
* **Hybrid RAG Logic:**
* **Dynamic Stream:** Retrieves the specific vehicle's sensor logs from the last 60 seconds.
* **Static Stream:** Retrieves relevant repair procedures from indexed PDF manuals.



### 3. `[CLIENT]` The Mobile Interface

* **Function:** A cross-platform (iOS/Android) application built with Python Flet.
* **Features:** Live gauge dashboard (<200ms latency) and an interactive AI chat interface.

---

## ◼ PROJECT STRUCTURE

```text
OBD-Cortex/
├── 📂 Embedded-Automotive-Edge/      # [The Body]
│   ├── car_logger.py                 # Production CAN Bus Logger
│   ├── vehicle_sim.py                # Development Simulator
│   └── .env                          # Hardware Secrets
│
└── 📂 Hybrid-Automotive-RAG/         # [The Brain]
    ├── server.py                     # FastAPI Gateway
    ├── obd_cortex_chat.py            # RAG Logic Core
    ├── ingestor.py                   # PDF -> Vector DB Utility
    ├── data/                         # PDF Manuals Directory
    └── mobile_app.py                 # Flet Frontend UI

```

---

## ◼ DEMONSTRATION (Simulation Mode)

You can deploy the full stack locally without a physical vehicle using the built-in **Digital Twin Simulator**.

<details>
<summary><strong>► Step 1: Initialize the Brain (Click to expand)</strong></summary>




Start the backend API to handle intelligence and database connections.

```bash
git clone [https://github.com/YOUR_USERNAME/Hybrid-Automotive-RAG.git](https://github.com/YOUR_USERNAME/Hybrid-Automotive-RAG.git)
cd Hybrid-Automotive-RAG
pip install -r requirements.txt
uvicorn server:app --reload
# Status: API listening on [http://0.0.0.0:8000](http://0.0.0.0:8000)

```

</details>

<details>
<summary><strong>► Step 2: Start the Vehicle Simulator</strong></summary>




This script generates synthetic CAN bus traffic (RPM, Speed, DTCs) to mimic a driving car and pushes it to MongoDB.

```bash
git clone [https://github.com/YOUR_USERNAME/Embedded-Automotive-Edge.git](https://github.com/YOUR_USERNAME/Embedded-Automotive-Edge.git)
cd Embedded-Automotive-Edge
python vehicle_sim.py
# Output: 📡 [SENT] RPM: 2450 | Temp: 98°C | DTC: P0300

```

</details>

<details>
<summary><strong>► Step 3: Launch the Dashboard</strong></summary>




Open the mobile app to view the live stream and interact with the AI.

```bash
# Inside Hybrid-Automotive-RAG folder
flet run mobile_app.py

```

</details>

---

## ◼ TECH STACK SPECIFICATIONS

| Layer | Technology | Justification |
| --- | --- | --- |
| **Edge OS** | Yocto / Linux | Optimized for low-power, headless embedded execution. |
| **Protocol** | SocketCAN | Native Linux kernel support for ISO 15765-4 standards. |
| **API** | FastAPI | Asynchronous concurrency for handling multiple vehicle streams. |
| **Storage** | MongoDB Atlas | Unified storage for Time-Series (Telemetry) and Vector (AI). |
| **Inference** | Gemini 1.5 Flash | High reasoning capability with low inference latency. |

---
