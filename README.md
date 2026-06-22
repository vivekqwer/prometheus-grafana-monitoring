# Prometheus + Grafana Monitoring Stack
> Production-style observability stack: Prometheus, Grafana, node-exporter, and Alertmanager, deployable via Docker Compose or Kubernetes.

## 📌 Overview
This project provisions a complete metrics-monitoring pipeline. **node-exporter** exposes host-level metrics (CPU, memory, disk, network). **Prometheus** scrapes those metrics on a fixed interval, evaluates alerting rules, and forwards firing alerts to **Alertmanager**, which routes notifications to Slack/webhook receivers. **Grafana** queries Prometheus as a datasource and renders auto-provisioned dashboards. The same Prometheus core is also packaged as Kubernetes manifests for cluster deployment.

## 🏗️ Architecture
![Architecture](architecture.svg)

## 🛠️ Tech Stack
- **Prometheus** v2.53 — metrics collection, storage (TSDB), rule evaluation
- **Alertmanager** v0.27 — alert routing, grouping, inhibition, notifications
- **node-exporter** v1.8 — host metrics exporter
- **Grafana** v11.1 — visualization with provisioned datasources and dashboards
- **Docker Compose** — local/single-host orchestration
- **Kubernetes** (apps/v1, v1) — cluster deployment via Namespace, ConfigMap, Deployment, Service

## ✅ Prerequisites
- Docker Engine 20.10+ and Docker Compose v2 (for the compose path)
- `kubectl` configured against a cluster (for the Kubernetes path)
- Ports `9090`, `9093`, `9100`, `3000` free on the host

## 🚀 How to Run

### Docker Compose
```bash
docker compose up -d
```

Then open:
- Prometheus: http://localhost:9090
- Alertmanager: http://localhost:9093
- Grafana: http://localhost:3000 (default credentials: `admin` / `admin`)
- node-exporter metrics: http://localhost:9100/metrics

Verify Prometheus targets at http://localhost:9090/targets and active alerts at http://localhost:9090/alerts.

Tear down:
```bash
docker compose down            # keep data volumes
docker compose down -v         # remove data volumes
```

### Kubernetes
```bash
kubectl apply -f k8s/prometheus-deployment.yaml
```

Verify and access:
```bash
kubectl get all -n monitoring
kubectl port-forward -n monitoring svc/prometheus 9090:9090
```
Then open http://localhost:9090

## 💡 Skills Demonstrated
- Designing a multi-component monitoring/observability pipeline
- Prometheus scrape configuration and PromQL alerting rules (`InstanceDown`, `HighCpuLoad`, `HighMemoryUsage`, `LowDiskSpace`)
- Alertmanager routing, receivers, and inhibition rules
- Grafana provisioning-as-code (datasources + dashboards via files)
- Authoring valid Grafana dashboard JSON with PromQL targets
- Containerized orchestration with Docker Compose (named volumes, custom networks, healthchecks)
- Translating the same workload into Kubernetes manifests (Namespace, ConfigMap, Deployment, Service, probes)
