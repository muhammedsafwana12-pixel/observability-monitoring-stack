# Container Observability & Monitoring Stack (Docker + Prometheus + Grafana)

A multi-container monitoring stack built with Docker Compose to collect and visualize real-time container metrics.

## Architecture
- **cAdvisor (`localhost:8080`)**: Exports live CPU, memory, and network metrics from running Docker containers.
- **Prometheus (`localhost:9090`)**: Scrapes metrics every 5 seconds from `cadvisor` and `prometheus`.
- **Grafana (`localhost:3000`)**: Connects to Prometheus (`http://safwan-prometheus:9090`) and visualizes container performance via Dashboard ID `14282`.

## Quick Start
```bash
docker compose up -d
