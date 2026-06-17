# SCI Dashboard Suite

A comprehensive set of data visualization and monitoring dashboards for tracking **Software Carbon Intensity (SCI)** and energy consumption metrics across cloud and serverless environments. Built with InfluxDB, Grafana, and Python for automated data processing and real-time sustainability insights.

---

## Project Overview

This suite consists of two specialized dashboards:

### 1. **SCI Cloud Dashboard**

Monitors software carbon intensity and energy consumption metrics for cloud infrastructure deployments in India (Mumbai and Bengaluru regions).

- **Tech Stack**: Python, InfluxDB, Grafana, Docker Compose, Electricity Maps API
- **Data Source**: Excel files with SCI metrics and live grid emission factor data
- **Location**: `SCI-Cloud-Dashboard/cloud/`

### 2. **SCI Serverless Dashboard**

Tracks energy consumption and carbon intensity for serverless applications, including AWS Lambda, DynamoDB, S3, API Gateway, and Rekognition services.

- **Tech Stack**: Python, InfluxDB, Grafana, Docker Compose
- **Data Source**: Excel files with serverless metrics and energy calculations
- **Location**: `SCI-Serverless-Dashboard/serverless/`

---

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Python 3.9+
- Git

### Setup & Run Both Dashboards

```bash
# 1. Start Cloud Dashboard infrastructure
cd SCI-Cloud-Dashboard/cloud
docker compose up -d
pip install pandas numpy influxdb-client openpyxl python-dotenv requests
python3 data_processor.py

# 2. Start Serverless Dashboard infrastructure (in another terminal)
cd SCI-Serverless-Dashboard/serverless
docker compose up -d
pip install influxdb-client pandas openpyxl requests
python3 energy_simulator.py

# 3. Access Grafana
# Open browser: http://localhost:3000
# Login: admin / admin
```

---

## Project Structure

```
SCI Dashboard/
├── SCI-Cloud-Dashboard/
│   └── cloud/
│       ├── data_processor.py          # Process Excel files → InfluxDB
│       ├── query_influxdb.py          # Query and retrieve InfluxDB data
│       ├── sample-data/               # Sample Excel files with SCI metrics
│       ├── grafana-dashboards/        # Dashboard JSON definitions
│       ├── grafana-provisioning/      # Grafana datasource & dashboard config
│       ├── docker-compose.yml         # InfluxDB + Grafana setup
│       └── README.md                  # Cloud dashboard documentation
│
├── SCI-Serverless-Dashboard/
│   └── serverless/
│       ├── energy_simulator.py        # Process serverless metrics → InfluxDB
│       ├── energy_metrics_calculator.py  # Calculate energy metrics
│       ├── sample-data/               # Sample Excel files with serverless metrics
│       ├── grafana-dashboards/        # Dashboard JSON definitions
│       ├── grafana-provisioning/      # Grafana datasource & dashboard config
│       ├── docker-compose.yml         # InfluxDB + Grafana setup
│       └── README.md                  # Serverless dashboard documentation
│
└── README.md                          # This file
```

---

## 🔑 Key Features

### Cloud Dashboard

- Automated processing of Excel-based SCI metrics
- Real-time Grid Emission Factor (GEF) integration via Electricity Maps API
- Regional carbon intensity tracking (Mumbai, Bengaluru)
- Comparative SCI analysis dashboards
- Docker-based infrastructure (zero local setup required)

### Serverless Dashboard

- Energy consumption monitoring for AWS serverless services
- Per-service energy breakdowns (Lambda, DynamoDB, S3, API Gateway, Rekognition)
- Automated energy metric calculations
- Sample data for demonstration and testing
- Docker-based infrastructure

### General Features

- **Docker Containerization**: All services containerized for portability
- **Grafana Dashboards**: Pre-built, ready-to-use visualizations
- **Environment Configuration**: `.env` file support for credentials
- **Time-Series Data**: InfluxDB for efficient metric storage**Automated Provisioning**: Grafana dashboards auto-load on startup

---

## Detailed Setup

For comprehensive setup instructions, including environment configuration and troubleshooting:

- **Cloud Dashboard**: See [SCI-Cloud-Dashboard/cloud/README.md](SCI-Cloud-Dashboard/cloud/README.md)
- **Serverless Dashboard**: See [SCI-Serverless-Dashboard/serverless/README.md](SCI-Serverless-Dashboard/serverless/README.md)

---

## File Descriptions

### Cloud Dashboard Core Files

| File                   | Purpose                                                                                  |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| `data_processor.py`  | Reads Excel files, calculates SCI metrics, fetches live GEF data, and writes to InfluxDB |
| `query_influxdb.py`  | Query utility for retrieving stored metrics from InfluxDB                                |
| `docker-compose.yml` | Defines InfluxDB and Grafana container services                                          |
| `sample-data/`       | Contains sample Excel files for testing and demonstration                                |

### Serverless Dashboard Core Files

| File                             | Purpose                                                                                         |
| -------------------------------- | ----------------------------------------------------------------------------------------------- |
| `energy_simulator.py`          | Processes serverless metrics from Excel and populates InfluxDB                                  |
| `energy_metrics_calculator.py` | Calculates energy consumption and carbon metrics                                                |
| `docker-compose.yml`           | Defines InfluxDB and Grafana container services                                                 |
| `sample-data/`                 | Contains sample Excel files for 5 AWS services (Lambda, DynamoDB, S3, API Gateway, Rekognition) |

---

## Data Flow

```
Excel Files (sample-data/)
         ↓
   Python Processor
   ├─ Parses metrics
   ├─ Calculates SCI/Energy
   └─ Fetches Live GEF (Cloud only)
         ↓
   InfluxDB (Time-Series Database)
         ↓
   Grafana Dashboards
         ↓
   Web Browser (http://localhost:3000)
```

---

## Environment Configuration

Both dashboards support custom configuration via `.env` files:

### Cloud Dashboard `.env`

```env
GEF_API_TOKEN=your_electricity_maps_api_key
USE_WEB_GEF=true
```

### Serverless Dashboard `.env`

```env
ELECTRICITY_MAPS_API_KEY=your_api_key
```

Obtain API keys from [Electricity Maps](https://www.electricitymap.org/).

---

## Docker Commands

```bash
# Start services
docker compose up -d

# View logs
docker compose logs -f grafana

# Restart services
docker compose restart

# Stop and remove containers & volumes
docker compose down -v
```

---

## Accessing the Dashboards

1. **Grafana URL**: `http://localhost:3000`
2. **Default Credentials**: `admin` / `admin`
3. **Navigate to**: Dashboards → Sustainability folder
4. **Select**:
   - "SCI Comparative Dashboard" (Cloud)
   - "Sustainability Dashboard" (Serverless)

---

## 📊 Sample Data

Sample Excel files are provided in `sample-data/` directories for both dashboards. These include realistic SCI and energy metrics for demonstration and testing purposes.

To use your own data:

1. Replace Excel files in `sample-data/`
2. Re-run the data processor script
3. Refresh Grafana dashboard

---

## Troubleshooting

### Dashboard Not Visible in Grafana

```bash
# Fix file permissions
chmod -R 755 grafana-provisioning/
chmod -R 755 grafana-dashboards/

# Restart Grafana
docker compose restart grafana
```

### InfluxDB Connection Issues

- Ensure Docker containers are running: `docker compose ps`
- Check InfluxDB logs: `docker compose logs influxdb`
- Verify network connectivity between containers

### Python Dependency Issues

```bash
pip install --upgrade pip
pip install -r requirements.txt  # if available
```

---

## Tested Environments

- Python 3.9, 3.10, 3.11
- Docker 20.10+
- Docker Compose 1.29+
- Linux (Ubuntu 20.04+)
