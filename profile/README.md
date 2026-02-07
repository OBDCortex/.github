# OBD-Cortex: Intelligent Automotive Diagnostics

## 🔧 Project Overview

**OBD-Cortex** is an end-to-end IoT platform designed to democratize vehicle maintenance. It connects a physical vehicle network to a cloud-based AI to provide professional-grade diagnostics.

The system is decoupled into three primary components:

1. **The Body (Edge):** A Raspberry Pi that captures raw CAN Bus data from the OBD-II port.
2. **The Brain (Cloud):** A **Hybrid RAG** engine that combines live telemetry with static repair manuals.
3. **The Face (App):** A mobile interface for drivers to view gauges and chat with the AI mechanic.

It operates on a **"Two-Stream" Architecture**:

* **Stream A (Knowledge):** Semantic search over PDF Repair Manuals (Static).
* **Stream B (Context):** Real-time ingestion of vehicle sensor logs (Dynamic).

---

## 🏗 System Architecture

The architecture ensures data is captured reliably at the edge while heavy cognitive processing is offloaded to the cloud.

```text
[ VEHICLE / ECU ] ─── (OBD-II Cable) ───┐
                                        │
                                        ▼
                               [ RASPBERRY PI EDGE ]
                                        │
                                        ▼
(Stream B: Live Telemetry) ──▶ [ MongoDB Time-Series Collection ] ──┐
                                                                    │
                                                                    ▼
[ REPAIR MANUALS (PDF) ] ────▶ [ MongoDB Vector Store ] ────────▶ [ HYBRID RAG ENGINE ] ──▶ [ Google Gemini API ]
      ▲                                                             │
      │                                                             ▼
(Stream A: Static Knowledge)                                [ MOBILE APP (Flet) ]

```

---

## 📂 Sub-Repositories

This project is modular. Please visit the specific repositories for installation instructions:

### 1. [Embedded-Automotive-Edge](https://www.google.com/search?q=https://github.com/YOUR_USERNAME/Embedded-Automotive-Edge)

* **Role:** Hardware & Data Acquisition.
* **Tech:** Raspberry Pi 4, CAN HAT, Python (SocketCAN).
* **Function:** Reads RPM, Speed, and DTCs and pushes to MongoDB.

### 2. [Hybrid-Automotive-RAG](https://github.com/YOUR_USERNAME/Hybrid-Automotive-RAG)

* **Role:** Intelligence & Backend API.
* **Tech:** FastAPI, LangChain, Google Gemini.
* **Function:** Processes the data streams and generates diagnostic advice.

---

## 🚀 Quick Start (Simulation Mode)

You can run the entire ecosystem locally without a physical car.

1. **Start the Brain:**
```bash
cd Hybrid-Automotive-RAG
uvicorn server:app --reload

```


2. **Start the Simulator:**
```bash
cd Embedded-Automotive-Edge
python vehicle_sim.py

```


3. **Run the App:**
```bash
flet run mobile_app.py

```
