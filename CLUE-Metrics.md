
# CLUE Metrics

This page documents all metrics that CLUE collects (via Prometheus) and derives (in `eval_master.ipynb` and in the CLUE paper).

---

## 1. Prometheus‑Collected Metrics

CLUE’s **Observer** scrapes these endpoints:

| **Layer**     | **Source**                     | **Key Metrics**                                                                                       |
| ------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------- |
| **Application** | Locust (workload generator)  | • Total requests  
||| • Success vs. failure counts  
||| • Per‑request latency (p50, p90)                       |
| **Service**   | Kubernetes Metrics Server      | • `container_cpu_usage_seconds_total` (CPU seconds)  
||| • `container_memory_usage_bytes` (bytes)               |
| **Platform**  | Node Exporter                  | • `node_cpu_seconds_total`  
||| • `node_memory_MemAvailable_bytes` (bytes)  
||| • Network I/O / disk I/O (bytes)                       |
|               | Kepler                         | • Pod energy consumption (Wh) via Intel RAPL or IPMI     |
| **Isolation** | Scaphandre                     | • Host node power draw (W)                              |
| **Physical**  | Smart‑plug (Tapo)              | • Whole‑machine power draw (W)                          |

> **Note:** Container‑level metrics include labels for `pod`, `namespace`, and the CLUE experiment/variant.

---

## 2. Derived Metrics & Formulas

| **Metric** | **Unit**      | **Definition**                                                                                                              |
| ---------- | ------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **WR**     | Ws/request    | Work per Request  
  = (Total Pod Energy (Wh) * 3600) / Successful Requests                                                                     |
| **RO**     | fraction (0–1)| Runtime Overhead  
  = ((Node CPU + Node Memory) – (sum of Pod CPU + sum of Pod Memory))  
                                 / (sum of Pod CPU + sum of Pod Memory)                        |
| **RU**     | fraction (0–1)| Resource Utilization  
  = (sum of CPU used + sum of Memory used)  
                                 / (sum of CPU limit + sum of Memory limit)                        |
| **RE**     | Ws            | Scaling Waste  
  Energy consumed by replicas whose CPU & memory utilization both fall below 49%, summed over time.                          |
| **AC**     | Wh            | Auxiliary Cost  
  = Smart‑plug total Wh – (sum of Pod Energy (Kepler Wh) + Host Energy (Scaphandre Wh))                                      |
| **TC**     | USD           | Total Cost  
  The monetary cost under a second‑based billing model (vCPU‑sec, GB‑sec rates).                                               |
| **FR**     | fraction (0–1)| Failure Rate  
  = Failed Requests / Total Requests                                                                                          |
| **Rqs**    | req/sec       | Throughput  
  Average successful requests per second (from Locust).                                                                       |
| **Lat p50 / p90** | seconds | Request latency percentiles:  
|||  • p50 = median latency (50% of requests faster)  
|||  • p90 = 90th‑percentile latency (90% of requests faster)  

---

*Last updated: May 6 2025*  
