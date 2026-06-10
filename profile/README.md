# OBD-Cortex: Automotive Diagnostic System

## Project Overview

**OBD-Cortex** is a distributed IoT and AI platform for vehicle diagnostics. It acquires raw CAN Bus telemetry from vehicles and processes it through a cloud-based hybrid Retrieval-Augmented Generation (RAG) engine.

The architecture is divided into six specialized components:

1. **Edge (Raspberry Pi)**: Physical data acquisition from the OBD-II port.
2. **Edge_Service (FastAPI)**: Webhook gateway for high-frequency telemetry ingestion.
3. **Admin_Service (FastAPI)**: Backend for system management and vector ingestion.
4. **MobileApp_Service (FastAPI)**: The hybrid RAG engine powering conversational queries.
5. **Admin-Dashboard (Next.js)**: Web UI for managing manuals and device states.
6. **Mobile-Chat-App (Flutter)**: The end-user mobile application.

The system relies on a **Two-Stream** data flow:
* **Stream A (Static Knowledge):** Semantic search over PDF technical manuals using local SentenceTransformer embeddings.
* **Stream B (Live Context):** Real-time ingestion and decoding of vehicle sensor logs and Diagnostic Trouble Codes (DTCs).

---

## System Architecture

The architecture offloads processing from the vehicle edge to the cloud, allowing the mobile application to act strictly as a UI client.

```text
[ VEHICLE / ECU ] ─── (OBD-II Interface) ───┐
                                            │
                                            ▼
                               [ EDGE NODE (Raspberry Pi) ]
                                            │
                                            ▼
(Stream B: Live Telemetry) ──▶ [ EDGE_SERVICE (FastAPI) ] ──▶ [ MongoDB Time-Series ]
                                                                        │
                                                                        ▼
[ REPAIR MANUALS (PDF) ] ────▶ [ ADMIN_SERVICE (FastAPI) ] ─▶ [ MongoDB Vector Store ] ──▶ [ MOBILEAPP_SERVICE (RAG) ]
                                                                                                        │
                                                                                                        ▼
                                                                                                [ MOBILE APP (Flutter) ]
```

---

## Sub-Repositories

This project is modularized into independent repositories. Refer to the specific repository documentation for deployment and setup instructions.

### 1. Edge
* **Role:** Hardware & Data Acquisition.
* **Tech:** Python, python-can, SQLite.
* **Function:** Runs as a systemd daemon on a Raspberry Pi. Reads RPM, vehicle speed, and DTCs via a CAN HAT, buffers data locally during network outages, and pushes signed payloads to the cloud.

### 2. Edge_Service
* **Role:** Telemetry Gateway.
* **Tech:** Python, FastAPI, MongoDB.
* **Function:** A dedicated API for receiving high-throughput webhook payloads from edge nodes.

### 3. Admin_Service
* **Role:** Management Backend.
* **Tech:** Python, FastAPI, MongoDB.
* **Function:** Provides endpoints for user administration and managing asynchronous ingestion of PDF manuals into the vector database.

### 4. Admin-Dashboard
* **Role:** Administrative UI.
* **Tech:** Next.js, React, Node.js.
* **Function:** A web dashboard for administrators to monitor connected nodes and upload technical documents.

### 5. MobileApp_Service
* **Role:** AI & Conversational Backend.
* **Tech:** Python, FastAPI, LangChain, SentenceTransformers, Gemini API.
* **Function:** Hosts the local embedding model and executes RAG workflows. It merges live vehicle telemetry with context retrieved from technical manuals to generate diagnostic responses.

### 6. Mobile-Chat-App
* **Role:** End-User Interface.
* **Tech:** Flutter, Dart.
* **Function:** A cross-platform mobile application. It queries the `MobileApp_Service` via REST APIs to display real-time gauges and provide a chat interface for diagnostic troubleshooting.

---

## Local Environment Setup

Each repository includes a `.env.example` file and a `README.md` detailing local execution steps.

For backend services:
1. Initialize a Python virtual environment (`python -m venv venv`).
2. Install dependencies (`pip install -r requirements.txt`).
3. Run via Uvicorn (`uvicorn src.main_api:app --reload`).

For the mobile application:
1. Install Flutter and Android Studio SDK.
2. Ensure an emulator is running or a device is connected via USB debugging.
3. Run the application (`flutter run`).
