## Additional Metrics

This page documents new sustainability and performance metrics we consider adding to CLUE’s benchmarking results. We cover:

1. **Prometheus-native metrics** not yet scraped  
2. **Kubernetes/cluster metrics** from kube-state, kubelet, scheduler  
3. **Research-inspired metrics** (carbon, PUE, tail latency…)  
4. **Recommendations** on integration effort and value  

---

### 1. Prometheus-Native Metrics

CLUE already ingests basic CPU/memory and energy readings. The following additional metrics come “for free” from cAdvisor, kubelet and node-exporter—no new exporters needed:

| Metric                                                                 | Purpose                                                                                      | Category               | Effort        |
|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|------------------------|---------------|
| `container_cpu_cfs_throttled_seconds_total`                            | Cumulative time containers were throttled by CFS quota — indicates CPU pressure and waste. | Performance wastage   | Easy          |
| `container_memory_failures_total`                                      | Count of OOM kills or allocation failures inside containers.                                | Reliability           | Easy          |
| `container_network_receive_bytes_total`<br>`_transmit_bytes_total`      | Total network I/O per container — correlates with NIC power draw and latency.               | I/O performance      | Easy          |
| `container_network_receive_packets_dropped_total`<br>`_transmit_packets_dropped_total` | Dropped packet counts — wasted retries & energy.                                            | Quality              | Easy          |
| `container_fs_reads_bytes_total`<br>`_writes_bytes_total`               | Disk I/O volume per container — impacts storage energy use.                                  | I/O performance      | Easy          |
| `container_fs_io_time_seconds_total`                                   | Time spent in block I/O — reveals storage busy-time overhead.                                | I/O performance      | Easy          |
| `container_cpu_user_seconds_total`<br>`_system_seconds_total`           | Breakdown of CPU time in user vs kernel space — helps isolate OS overhead.                   | Performance          | Easy          |
| `container_memory_working_set_bytes`                                   | Actual working-set memory use (excludes cache) — shows true memory pressure.                 | Performance          | Easy          |

---

### 2. Kubernetes & Cluster Metrics

Enable kube-state-metrics, kubelet and scheduler endpoints to gather these higher-level insights:

| Metric                                                          | Purpose                                                                             | Source                        | Effort        |
|-----------------------------------------------------------------|-------------------------------------------------------------------------------------|-------------------------------|---------------|
| `kube_pod_container_status_restarts_total`                      | Total restarts per container — reliability overhead and wasted restart energy.      | kube-state-metrics            | Easy          |
| `kube_horizontalpodautoscaler_status_current_replicas`<br>`_desired_replicas` | HPA scaling behavior — correlates with scaling waste (RE).                           | kube-state-metrics            | Easy          |
| `kube_pod_container_resource_requests_cpu_cores`<br>`_memory_bytes` | Configured requests & limits — refines RU and RO calculations.                      | kube-state-metrics            | Easy          |
| `kube_node_status_allocatable_cpu_cores`<br>`_memory_bytes`     | Node capacity vs actual use — cluster-wide utilization.                              | kube-state-metrics / Metrics API | Easy       |
| `scheduler_pod_scheduling_duration_seconds_bucket`              | Pod scheduling latency histogram — measures orchestration delay.                     | kube-scheduler’s Prometheus   | Moderate      |
| `kubelet_volume_stats_used_bytes`                               | Volume usage per PV — storage efficiency and I/O overhead.                          | Kubelet metrics endpoint      | Moderate      |

---

### 3. Research-Informed Metrics

Drawing on recent energy-efficiency and sustainability studies, consider these additions:

| **Metric**                      | **Formula**                                                            | **Description**                                                                                 | **Effort**                           |
|---------------------------------|------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------|
| **CO₂ emissions per request**   | `CO2e/request = (Energy Wh × CO2 g/Wh) ÷ 1000`                         | Translates energy use into grams of CO₂ emitted per request. Requires regional carbon data feed. | Moderate – needs external API/data   |
| **Power Usage Effectiveness (PUE)** | `PUE = Total facility power ÷ IT equipment power`                   | Data-center efficiency metric capturing cooling/PDU overhead.                                   | High – needs facility-level power data|
| **Performance-per-Watt (RPS/W)**  | `RPS/W = (Requests/sec) ÷ (Avg. total power W)`                       | Shows how many requests are served per watt of power.                                           | Easy – derived from existing metrics  |
| **Idle Power Ratio**            | `IdleRatio = Idle host power W ÷ Active host power W`                  | Quantifies energy proportionality by comparing idle vs active host draw.                        | Easy – uses existing Scaphandre/Tapo data |
| **Tail Latency (p99, p999)**    | `p99 = 99th-percentile latency`<br>`p999 = 99.9th-percentile latency` | Captures worst-case request latencies for SLA compliance.                                       | Easy – extend Locust/PromQL queries   |

---

### 4. Directions of Improvement: 

### A. **Workload & QoS Package** 🎯  
**Goal:** Capture user-facing performance and reliability  
- **Includes:** Total requests, Throughput (Rqs), Latency p50/p90/p99, Failure Rate (FR), Container OOM & restart counts  
- **New Additions:**  
  - `container_memory_failures_total` (OOMs) → root-cause analysis of reliability  
  - Tail-latency (p99, p999) → SLA compliance focus  
- **CLUE2 Benefit:** Enables fine-grained SLA vs. energy trade-off studies; identify worst-case latency hotspots under energy-saving settings.

### B. **Resource Utilization & Overhead Package** ⚙️  
**Goal:** Measure how efficiently containers and nodes use allocated resources  
- **Includes:** RU, RO formulas, CPU throttling, CFS throttled seconds, working-set memory vs cache  
- **New Additions:**  
  - `container_cpu_cfs_throttled_seconds_total` → quantifies CPU contention and hidden waste  
  - `container_memory_working_set_bytes` → isolates actual memory pressure  
- **CLUE2 Benefit:** Pinpoints sub-optimal resource configurations; guides dynamic limit tuning to save energy without harming performance.

### C. **Scaling & Orchestration Package** 📈  
**Goal:** Assess cost of elasticity and scheduling  
- **Includes:** RE (scaling waste), HPA desired vs current replicas, scheduler latency  
- **New Additions:**  
  - `kube_horizontalpodautoscaler_status_*_replicas` → HPA behavior profiling  
  - `scheduler_pod_scheduling_duration_seconds_bucket` → orchestration delay overhead  
- **CLUE2 Benefit:** Optimizes autoscaling policies & cluster scheduling to reduce idle-orchestration energy waste.

### D. **Cluster & Platform Efficiency Package** 🖥️  
**Goal:** Understand node-level and data-center overheads  
- **Includes:** node CPU/Memory, Pod energy (Kepler), Host power (Scaphandre), Smart-plug power  
- **New Additions:**  
  - PUE (Total facility / IT power) → contextualizes computing energy in data-center efficiency  
  - CO₂ emissions per request → environmental impact metric  
- **CLUE2 Benefit:** Shifts focus beyond per-node energy to overall facility efficiency and carbon footprint.

### E. **I/O & Network Efficiency Package** 🌐  
**Goal:** Capture I/O-driven delays and energy usage  
- **Includes:** Network / disk I/O bytes, container fs I/O time  
- **New Additions:**  
  - Packet drop counters → wasted retries and energy  
  - Volume stats used bytes → storage efficiency  
- **CLUE2 Benefit:** Identifies I/O bottlenecks; balances I/O throughput vs. energy cost for storage and networking.

*Last updated: May 2025* 

