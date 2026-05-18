# Print Queue Sentry - Print Queue Anomaly Early Warning System

Collects hospital-wide print Spooler logs, uses EWMA control charts to establish baselines, and treats print queue backlog as a leading indicator of HIS performance degradation to alert the IT department in advance.

## Project Background

In a hospital environment, abnormal print queues are often an early signal of HIS (Hospital Information System) performance degradation. When printer queues become backlogged, it typically means:
- Server overload
- Print service process stalling
- Network issues
- Hardware device failure

This system monitors print queue status in real-time, using EWMA (Exponentially Weighted Moving Average) control chart technology from Statistical Process Control (SPC) to establish a normal baseline, issuing alerts when queue behavior deviates from the baseline.

## Core Features

- **Print Queue Collection**: Collects real-time queue status via Windows WMI/Spooler API
- **EWMA Control Chart Analysis**: Builds baselines from historical data to detect anomalous fluctuations
- **Multi-level Alerts**: INFO / WARNING / CRITICAL three-tier alerts
- **Real-time Visualization**: Nurse station dashboard, WebSocket real-time push
- **REST API**: Complete data API interface
- **Cross-platform CLI**: TypeScript command-line tool

## Technical Architecture

```
print-queue-sentry/
├── src/
│   ├── python/           # Python data collection + analysis engine
│   │   ├── collector.py        # Print queue collector
│   │   ├── ewma_engine.py      # EWMA control chart engine
│   │   ├── baseline_manager.py # Baseline persistence
│   │   ├── alert_engine.py     # Alert rule engine
│   │   ├── main.py            # Main entry point
│   │   └── api_server.py      # FastAPI REST API
│   ├── ts/              # TypeScript CLI + Web service
│   │   ├── cli.ts             # CLI entry
│   │   ├── python_bridge.ts   # Python bridge layer
│   │   ├── websocket_server.ts # WebSocket service
│   │   └── web_api.ts         # Express proxy API
│   └── web/             # Frontend visualization
│       ├── dashboard.html      # Nurse station dashboard
│       └── ewma_chart.js      # EWMA control chart module
├── scripts/             # Deployment scripts
├── tests/               # Test files
└── docs/                # Documentation
```

## Installation

### Prerequisites

- Python 3.9+
- Node.js 18+
- Windows Server / Windows 10+ (Print Spooler API only available on Windows)

### Installation Steps

1. **Clone the project**
```bash
git clone <repository-url>
cd print-queue-sentry
```

2. **Install Python dependencies**
```bash
pip install -r requirements.txt
```

3. **Install Node.js dependencies**
```bash
npm install
```

4. **Compile TypeScript**
```bash
npm run build
```

## Usage

### Quick Start

#### Demo Mode (no real print server required)

```bash
cd print-queue-sentry
python src/python/main.py --demo
```

This uses simulated data to cycle through three scenarios: normal, mild backlog, and severe backlog.

#### Real Monitoring Mode

```bash
# Configure printer list (edit config.yaml)
python src/python/main.py
```

### CLI Commands

```bash
# Real-time monitoring (with color output)
print-queue-sentry monitor

# Single collection snapshot
print-queue-sentry snapshot

# View current baseline
print-queue-sentry baseline show

# View system status
print-queue-sentry status

# View recent alerts
print-queue-sentry alerts recent --count 20

# Health check
print-queue-sentry health
```

### Web Dashboard

After starting the service, access `http://localhost:3000` to view the visualization dashboard.

## Configuration

### config.yaml Main Configuration Items

```yaml
monitoring:
  interval: 60              # Collection interval (seconds)
  dry_run_mode: false        # Demo mode

alert:
  thresholds:
    info: 1.5   # σ multiplier
    warning: 2.0
    critical: 3.0
    max_age_seconds: 300     # Max queue wait time

baseline:
  window_size: 100          # Historical data points for baseline
  lambda: 0.3               # EWMA smoothing coefficient

printers:
  - host: \\printsrv001
    name: Outpatient Printer 001
    enabled: true
```

## EWMA Control Chart Description

EWMA (Exponentially Weighted Moving Average) control chart is a statistical process control tool suitable for detecting continuous small drifts.

- **λ (lambda)**: Smoothing coefficient, closer to 1 means more weight on recent data
- **UCL/LCL**: Upper/Lower control limits, calculated based on historical data
- **process_mean**: Process mean

When a new EWMA statistic exceeds the control limit, the system determines it as anomalous and issues an alert.

## Directory Structure

```
print-queue-sentry/
├── data/                   # Data storage
│   ├── baseline.json       # EWMA baseline parameters
│   └── alert_history.json  # Alert history
├── logs/                   # Log files
│   ├── print-queue-sentry.log
│   └── alerts.jsonl        # Alert log (JSONL format)
├── src/
│   ├── python/             # Python backend
│   ├── ts/                 # TypeScript CLI
│   └── web/                # Web frontend
└── scripts/                # Deployment scripts
```

## Development

### Running Tests

```bash
# Python tests
pytest tests/python/ -v

# Node.js tests
npm test

# Integration tests
npm run test:integration
```

### Build

```bash
npm run build
```

## FAQ

**Q: Shows "Print Spooler API not available"**
A: This system depends on the Windows Print Spooler service. Please ensure it runs on Windows, or use `--demo` parameter to enter demo mode.

**Q: How to add a new printer?**
A: Add the new printer configuration in the `printers` list in `config.yaml`.

**Q: Email notification not received for alerts**
A: Check if the SMTP configuration in `config.yaml` is correct and ensure the network can reach the mail server.

## License

MIT License

---

## Support the Author

If you find this project helpful, feel free to buy me a coffee! ☕

![Buy Me a Coffee](buymeacoffee.png)

**Buy me a coffee (crypto)**

| Chain | Address |
|-------|---------|
| BTC | `bc1qc0f5tv577z7yt59tw8sqaq3tey98xehy32frzd` |
| ETH / USDT | `0x3b7b6c47491e4778157f0756102f134d05070704` |
| SOL | `6Xuk373zc6x6XWcAAuqvbWW92zabJdCmN3CSwpsVM6sd` |
