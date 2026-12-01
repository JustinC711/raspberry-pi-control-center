
# Raspberry Pi 5 Control Center

A custom-built Raspberry Pi 5 dashboard combining real-time system monitoring, Windows gaming PC telemetry, and a minimalist ultrawide touchscreen interface.

## Dashboard Preview

![Raspberry Pi 5 Control Center Dashboard](screenshots/home-dashboard-2026-11-14.png)

## Project Overview

The goal of this project is to transform a Raspberry Pi 5 into a dedicated touchscreen control center for monitoring computers, managing devices, and eventually overseeing a home network and homelab.

This project is also a hands-on learning experience focused on Linux, Python, networking, web development, troubleshooting, and Git.

## Current Features

- Live Raspberry Pi CPU temperature and usage monitoring
- Raspberry Pi memory, storage, and uptime statistics
- Live Raspberry Pi network upload and download monitoring
- Windows gaming PC CPU and GPU telemetry using LibreHardwareMonitor
- Windows GPU video memory (VRAM) monitoring
- Moon phase and illumination information
- Minimalist interface with progressive scenic backgrounds
- Three navigation sections: Home, PC Controls, and Homelab
- Touchscreen-oriented ultrawide layout (2560 × 720)
- Environment-based configuration for Windows telemetry credentials
- Configurable hardware sensor IDs and network interface
- Public configuration template for simplified installation

## Hardware

- Raspberry Pi 5 (8 GB RAM)
- NVMe SSD running Raspberry Pi OS
- 12.3-inch ultrawide touchscreen (2560 × 720)
- Windows gaming PC
- Local home network

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend HTTP server and system monitoring |
| psutil | Raspberry Pi system statistics |
| Skyfield | Astronomy calculations |
| HTML | Dashboard structure |
| CSS | Interface styling |
| JavaScript | Live data updates and navigation |
| LibreHardwareMonitor | Windows PC hardware telemetry |
| SSH | Remote Linux administration |
| Git & GitHub | Version control and documentation |
| Raspberry Pi OS | Linux operating environment |

## Architecture

The Raspberry Pi hosts the dashboard and collects its own system statistics locally.

A Python backend retrieves Windows gaming PC telemetry from LibreHardwareMonitor over the local network and provides selected statistics to the dashboard frontend.

JavaScript requests updated information from the backend and displays it in the custom interface.

## Installation & Setup

### Requirements

- Raspberry Pi running Raspberry Pi OS
- Python 3.13, pip, and venv
- Git
- Internet connection for initial setup
- Optional: Windows PC running LibreHardwareMonitor

### 1. Clone the Repository

```bash
git clone https://github.com/JustinC711/raspberry-pi-control-center.git
cd raspberry-pi-control-center
```

### 2. Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Download Required Astronomy Data

```bash
python scripts/setup_astronomy.py
```

This utility downloads and validates the DE421 ephemeris file required for moon phase and illumination calculations.

The data file is stored locally and excluded from Git.

### 5. Create a Local Configuration

```bash
cp -n .env.example .env
chmod 600 .env
```

The `.env.example` file provides a public configuration template with placeholder credentials and default settings.

Edit your local `.env` file to match your environment.

Never commit your actual `.env` file to GitHub.

### 6. Configure Windows Telemetry (Optional)

On the Windows PC:

1. Install and launch LibreHardwareMonitor.
2. Enable its HTTP server.
3. Configure authentication credentials.
4. Restrict incoming firewall access to the Raspberry Pi.

Update the following variables in your local `.env` file:

| Variable | Description |
|---|---|
| `PC_MONITOR_URL` | LibreHardwareMonitor JSON endpoint |
| `PC_MONITOR_USERNAME` | Authentication username |
| `PC_MONITOR_PASSWORD` | Authentication password |
| `PC_SENSOR_CPU_TEMP` | CPU temperature sensor ID |
| `PC_SENSOR_CPU_USAGE` | CPU usage sensor ID |
| `PC_SENSOR_GPU_TEMP` | GPU temperature sensor ID |
| `PC_SENSOR_GPU_USAGE` | GPU usage sensor ID |
| `PC_SENSOR_VRAM_USED` | Used GPU memory sensor ID |
| `PC_SENSOR_VRAM_TOTAL` | Total GPU memory sensor ID |

Hardware sensor IDs vary between systems. Inspect the LibreHardwareMonitor JSON response to identify the appropriate SensorId values for your hardware.

Windows telemetry is optional. If it is not needed, leave `PC_MONITOR_URL` and `PC_MONITOR_PASSWORD` empty.

### 7. Configure the Network Interface

List available network interfaces:

```bash
ip -br link
```

Set `NETWORK_INTERFACE` in your local `.env` file to the interface you want to monitor.

Common interfaces:

- `eth0` — Ethernet
- `wlan0` — Wi-Fi

The default interface is `eth0`.

Network statistics represent traffic passing through the selected Raspberry Pi interface, not total household network traffic.

### 8. Start the Dashboard

```bash
python server.py
```

Open the dashboard locally on the Raspberry Pi:

```text
http://127.0.0.1:8000
```

### 9. Verify the Backend

From another terminal on the Raspberry Pi:

```bash
curl http://127.0.0.1:8000/stats
curl http://127.0.0.1:8000/temp
curl http://127.0.0.1:8000/network
curl http://127.0.0.1:8000/pc-stats
```

Windows telemetry may return HTTP 503 when the Windows PC is offline, unconfigured, or LibreHardwareMonitor is unavailable.

## Security Considerations

- The dashboard server binds exclusively to `127.0.0.1`.
- Windows telemetry credentials are stored in local configuration rather than hardcoded into source files.
- Private configuration files are excluded from Git.
- The public `.env.example` file contains placeholder credentials only.
- Local configuration file permissions should be restricted to the owner.
- SSH key authentication and firewall rules are used in the development environment to restrict remote access.
- Windows telemetry access should be restricted to the Raspberry Pi through firewall rules.
- Git history has previously been scanned for accidentally committed secrets.
- Windows telemetry currently uses HTTP Basic Authentication over HTTP, which does not encrypt credentials or transmitted data.
- Encrypted device communication is planned for future development.
- The dashboard is intended for local use, not direct public internet exposure.

## Planned Features

- Interactive Windows PC controls
- Homelab and network monitoring
- Touchscreen navigation improvements
- Ambient display mode
- Improved telemetry reliability and configuration documentation
- Encrypted communication between devices

## Project Status

**Active Development**

This project is being developed as a hands-on learning experience while preparing for a career in information technology.

Development includes AI-assisted guidance, hands-on implementation, independent troubleshooting, and learning the underlying technologies.
