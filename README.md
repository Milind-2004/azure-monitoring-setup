# Azure Monitoring Setup

Production-grade monitoring configurations for Azure infrastructure using Prometheus, Grafana, and Azure Monitor.

## 📌 Overview
This repository contains:
- Prometheus scrape configurations for Azure VMs and containers
- Azure Monitor alert rules for CPU, Memory, Disk, and VM availability
- Grafana dashboard for infrastructure observability

## 📁 Structure
```
├── prometheus/
│   └── prometheus.yml              # Scrape config for VMs & containers
├── azure-monitor/
│   └── alert-rules.json            # Alert rules for core metrics
└── grafana/
    └── dashboards/
        └── azure-infra-dashboard.json  # Infrastructure overview dashboard
```

## 🚀 Prometheus Setup
```bash
# Run Prometheus with this config
docker run -d \
  -p 9090:9090 \
  -v $(pwd)/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```

## 📊 Grafana Setup
```bash
# Run Grafana
docker run -d \
  -p 3000:3000 \
  grafana/grafana

# Import dashboard
# Grafana UI → Dashboards → Import → Upload JSON file
```

## 🔔 Alert Rules Coverage
| Alert | Threshold | Severity |
|---|---|---|
| High CPU | > 85% for 5 mins | Warning |
| Low Memory | < 500MB | Warning |
| High Disk Usage | > 90% | Critical |
| VM Unavailable | Heartbeat lost | Critical |

## 📜 License
MIT
