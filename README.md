# RobRun‑Progress‑Tracker

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0d9488?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-65a30d?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-d97706?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0891b2?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

RobRun‑Progress‑Tracker is a lightweight, cross‑platform tool designed to monitor, log, and report the progress of robotic and autonomous systems in real time. Whether you’re developing a new robotic platform, testing autonomous navigation algorithms, or simply tracking the status of a fleet of robots, this repository provides a consistent, extensible framework for capturing key performance metrics, visualizing progress, and generating actionable reports. The project is built with modularity in mind, allowing developers to plug in custom data sources, output formats, and visualization back‑ends without altering the core logic.

---

## Overview

RobRun‑Progress‑Tracker was conceived to solve a common pain point in robotics development: the lack of a unified, easy‑to‑configure progress reporting system. In many research labs and industrial settings, each robot or simulation run is accompanied by a bespoke logging script, making it difficult to compare runs, reproduce results, or aggregate data across a fleet. This repository offers a single, well‑documented solution that:

* **Collects** real‑time telemetry from a variety of sources (ROS topics, serial ports, HTTP APIs, custom callbacks).
* **Stores** data locally in a structured format (SQLite, CSV, JSON) or streams it to cloud services.
* **Visualizes** progress through an interactive dashboard (built on Streamlit) and static plots (Matplotlib, Plotly).
* **Exports** comprehensive reports (PDF, Markdown, Excel) for stakeholder communication.
* **Extends** easily via plugins or configuration overrides.

The goal is to make progress tracking a first‑class citizen in every robotics project, enabling developers to focus on algorithmic innovation rather than boilerplate logging.

---

## Key Features

- **Cross‑Platform Compatibility**
 Works on Linux, macOS, and Windows without modification.

- **Plug‑and‑Play Data Sources**
 Supports ROS 1/2 topics, ROS 2 DDS messages, serial ports, TCP/UDP streams, and custom Python callbacks.

- **Configurable Persistence**
 Store logs in SQLite (default), CSV, or JSON. Optional cloud sync via AWS S3 or Azure Blob Storage.

- **Real‑Time Dashboard**
 Interactive Streamlit UI that displays live charts, status indicators, and error alerts.

- **Rich Reporting Engine**
 Generate PDF, Markdown, and Excel reports that include tables, plots, and metadata.

- **Extensible Architecture**
 Plugin system for custom data collectors, visualizers, or exporters. Add new metrics with minimal code.

- **Robust Error Handling**
 Automatic retries, graceful degradation, and detailed exception logs.

- **Unit and Integration Tests**
 Comprehensive test suite ensures reliability across environments.

- **Documentation and Examples**
 Detailed README, API reference, and example projects for rapid onboarding.

---

## Configuration

RobRun‑Progress‑Tracker is configured via a YAML file named `config.yaml` placed in the project root or in a user‑specified directory. Below is an exhaustive explanation of every configuration option.

```yaml
# config.yaml
# ==========================
# General Settings
general:
 project_name: "RobRun Demo"
 run_id: "2024-12-09-01"
 log_level: "INFO" # Options: DEBUG, INFO, WARNING, ERROR, CRITICAL
 output_dir: "./logs" # Base directory for all outputs
 timestamp_format: "%Y-%m-%d %H:%M:%S"

# Data Sources
data_sources:
 ros:
    enabled: true
    master_uri: "http://localhost:11311"
    topics:
      - name: "/robot/pose"
        type: "geometry_msgs/PoseStamped"
      - name: "/robot/velocity"
        type: "geometry_msgs/TwistStamped"
 serial:
    enabled: false
    port: "/dev/ttyUSB0"
    baudrate: 115200
    timeout: 1.0
 http:
    enabled: false
    endpoint: "http://localhost:8000/status"
    method: "GET"
    headers:
      Authorization: "Bearer <token>"
 custom_callbacks:
    - module: "custom_collectors.my_collector"
      function: "collect_data"
      schedule: "every 5 seconds"

# Storage Backend
storage:
 type: "sqlite" # Options: sqlite, csv, json
 sqlite:
    db_path: "logs/rob_run.db"
 csv:
    folder: "logs/csv"
 json:
    folder: "logs/json"

# Dashboard Settings
dashboard:
 enabled: true
 host: "0.0.0.0"
 port: 8501
 refresh_interval: 5 # Seconds
 theme: "dark"

# Exporter Settings
exporter:
 pdf:
    enabled: true
    template: "templates/report_template.html"
 markdown:
    enabled: true
 excel:
    enabled: true

# Plugin System
plugins:
 - path: "plugins/custom_visualizer.py"
 - path: "plugins/custom_exporter.py"

# Advanced Options
advanced:
 retry_attempts: 3
 retry_backoff: 2.0 # Seconds
 max_log_file_size_mb: 100
 cleanup_after_days: 30
```

### Explanation of Sections

1. **General Settings**
 * `project_name` and `run_id` are used to tag all logs and reports.
 * `log_level` controls verbosity; set to `DEBUG` during development.
 * `output_dir` is the root for all generated artifacts.
 * `timestamp_format` ensures consistent timestamp formatting across files.

2. **Data Sources**
 * Each source has an `enabled` flag, allowing you to switch sources on or off without editing code.
 * **ROS**: Specify `master_uri` and a list of topics with their message types.
 * **Serial**: Configure port, baud rate, and timeout.
 * **HTTP**: Define endpoint, method, and optional headers.
 * **Custom Callbacks**: Load Python modules dynamically; the function must return a dictionary of key/value pairs to be logged.

3. **Storage Backend**
 * Choose one of the supported back‑ends. SQLite is the default because it offers a balance of performance and ease of use.
 * For CSV or JSON, the folder path will contain one file per run, named by `run_id`.

4. **Dashboard Settings**
 * The Streamlit dashboard is optional; disable it if you only need headless logging.
 * `refresh_interval` controls how often the dashboard fetches new data.

5. **Exporter Settings**
 * PDF export uses a Jinja2 template; you can customize the layout.
 * Markdown and Excel exports are straightforward, generating a file per run.

6. **Plugin System**
 * Plugins are simple Python scripts located anywhere on the filesystem.
 * They must expose a specific interface: `register()` for visualizers or exporters.

7. **Advanced Options**
 * `retry_attempts` and `retry_backoff` govern how the system retries failed data collection.
 * `max_log_file_size_mb` triggers log rotation.
 * `cleanup_after_days` removes old logs automatically.

---

## Usage Steps

Below is a step‑by‑step guide to get RobRun‑Progress‑Tracker up and running in a typical robotics project.

### 1. Clone the Repository

```bash
git clone https://github.com/yourorg/RobRun-Progress-Tracker.git
cd RobRun-Progress-Tracker
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate # macOS/Linux
# .\.venv\Scripts\activate # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

The `requirements.txt` file contains all necessary packages: `pydantic`, `PyYAML`, `streamlit`, `matplotlib`, `plotly`, `jinja2`, `openpyxl`, and optional cloud SDKs.

### 4. Prepare the Configuration

Copy the example configuration and adjust values:

```bash
cp config.example.yaml config.yaml
```

Edit `config.yaml` to match your environment: enable ROS topics, set the serial port, or specify a custom collector.

### 5. Run the Collector

```bash
python -m robrun_tracker.collector
```

This command starts the data collection loop, reads from all enabled sources, and writes to the configured storage backend. The console will display status messages according to the chosen `log_level`.

### 6. Launch the Dashboard (Optional)

In a separate terminal:

```bash
streamlit run robrun_tracker/dashboard.py
```

Open your browser at `http://localhost:8501` (or the host/port you configured). The dashboard displays real‑time plots, a table of metrics, and a status indicator for each data source.

### 7. Export Reports

After the run completes or at any time you wish to generate a report:

```bash
python -m robrun_tracker.exporter --run-id 2024-12-09-01
```

The exporter will create a PDF, Markdown, and Excel file in the `output_dir` you specified. If you only need one format, adjust the exporter configuration accordingly.

### 8. Clean Up Old Data

The cleanup routine runs automatically on startup. To trigger it manually:

```bash
python -m robrun_tracker.cleanup
```

This removes any log files older than the `cleanup_after_days` threshold.

---
