# Grafana Observability Stack Implementation

## Overview

The CLUE framework includes a comprehensive Grafana observability stack that provides automated energy consumption monitoring and performance visualization. This implementation supports both local development and production Kubernetes environments with zero-configuration deployment.

## Architecture

The observability stack consists of three core components:

- **Prometheus**: Metrics collection and storage
- **Grafana**: Dashboard visualization and user interface  
- **Kepler**: Kubernetes-native energy consumption monitoring

## Deployment Options

### 🐋 Docker Compose (Local Development)

Perfect for local development and testing with automatic provisioning.

**Features:**
- Zero-configuration setup
- Automatic datasource configuration
- Dashboard auto-import
- Predictable port mapping

**Quick Start:**
```bash
docker compose up -d
```

## ⚙️ Observability Stack Overview

## 🔗 Access Points

### 🧪 Local Development
- **Grafana**: [http://localhost:3000](http://localhost:3000) (Login: `admin/prom-operator`)
- **Prometheus**: [http://localhost:9090](http://localhost:9090)
- **Kepler Metrics**: [http://localhost:9102/metrics](http://localhost:9102/metrics)

### ☸️ Kubernetes (Production)
- Fully integrated into CLUE's deployment workflow via **Helm Charts**
- Deployed automatically when `PRECONFIGURE_CLUSTER=true`

#### External Access (NodePort)
- **Grafana**: [http://localhost:30080](http://localhost:30080) (Login: `admin/prom-operator`)
- **Prometheus**: [http://localhost:30090](http://localhost:30090)

## 📁 Configuration Files

| File                      | Description                              |
|---------------------------|------------------------------------------|
| `prometheus.yml`          | Auto-configures Prometheus datasource    |
| `dashboards.yml`          | Enables dashboard auto-import            |
| `grafana_dashboard.json`  | Enhanced energy monitoring dashboard     |

## 📦 Helm Charts Used

- [`prometheus-community/kube-prometheus-stack`](https://artifacthub.io/packages/helm/prometheus-community/kube-prometheus-stack) – Complete monitoring solution
- [`kepler/kepler`](https://artifacthub.io/packages/helm/kepler/kepler) – Energy monitoring with ServiceMonitor enabled

## 🌟 Features

- ✅ Production-grade monitoring stack
- 🔍 ServiceMonitor integration for automatic service discovery
- 🌐 NodePort services for external access
- 🔐 RBAC compliance
- 🤖 Automatic deployment with CLUE experiments

---

## 📊 Metrics and Monitoring

### 🔋 Energy Consumption Metrics (Kepler)

| Metric                                 | Description                            | Use Case                            |
|----------------------------------------|----------------------------------------|--------------------------------------|
| `kepler_container_joules_total`        | Total energy consumption per container | Workload-specific energy attribution |
| `kepler_container_core_joules_total`   | CPU core energy consumption            | CPU efficiency analysis              |
| `kepler_container_dram_joules_total`   | DRAM energy consumption                | Memory usage optimization            |
| `kepler_node_package_joules_total`     | Node-level energy consumption          | System-wide energy monitoring        |

### 🌐 Network Activity Metrics

| Metric                                 | Description                            |
|----------------------------------------|----------------------------------------|
| `kepler_container_bpf_net_rx_irq_total`| Network receive interrupt activity     |
| `kepler_container_bpf_net_tx_irq_total`| Network transmit interrupt activity    |

### ⚙️ Performance Metrics

Collected via **kube-prometheus-stack**:
- CPU utilization and throttling
- Memory usage and limits
- Network throughput
- Storage I/O metrics
- Pod and node status

# 📊 Dashboard Features

## 🔍 Current Visualization Capabilities
- **Real-time Energy Monitoring**: Live tracking with configurable time ranges
- **Component-level Breakdown**: Separate CPU, DRAM, and network energy visualization
- **Trend Analysis**: Historical energy consumption patterns
- **Network Activity**: IRQ-based network monitoring
- **Carbon Footprint**: Environmental impact calculations
- **Multi-container Views**: Energy comparison across different workloads

## 🎨 Dashboard Panels

| Panel                      | Description                                |
|---------------------------|--------------------------------------------|
| **Total Energy Consumption**    | Overall energy usage trends                 |
| **Component Energy Breakdown**  | CPU vs DRAM vs Network energy               |
| **Network IRQ Activity**        | RX/TX interrupt monitoring                  |
| **Container Comparison**        | Energy usage across different containers    |
| **Carbon Footprint Calculator** | Environmental impact metrics                |

---

## ⚙️ Configuration Management

## 🛠 Centralized Configuration
All components use the centralized Prometheus endpoint specified in `clue-config.yaml`:

```yaml
config:
  prometheus_url: "http://clue-cluster-control-plane:30090"
```

## Troubleshooting
### Common Issues
Grafana not accessible:
```
# Check if services are running
kubectl get pods -l app.kubernetes.io/name=grafana

# Verify NodePort services
kubectl get svc | grep NodePort

# Alternative: Use port-forward
kubectl port-forward service/kps1-grafana 3080:80
```

Missing dashboards:

Check if dashboard file exists: [grafana_dashboard.json](vscode-file://vscode-app/c:/Users/admin/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Verify provisioning configuration
Import manually via Grafana UI: Dashboards → Import → Upload JSON
### No energy metrics:
```
# Check Kepler deployment
kubectl get pods -n kepler

# Verify ServiceMonitor
kubectl get servicemonitor -A

# Check Prometheus targets
# Access Prometheus UI → Status → Targets
```

### Configuration verification: 
```
# Test Prometheus connectivity
curl http://localhost:30090/api/v1/query?query=up

# Test Grafana API
curl -u admin:prom-operator http://localhost:30080/api/health

# Check Kepler metrics
curl http://localhost:9102/metrics | grep kepler_container
```