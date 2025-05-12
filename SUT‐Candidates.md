# Candidate SUTs for CLUE

This page evaluates several well‑known, research‑used, Helm‑deployable cloud‑native applications as potential second systems under test (SUT) for the CLUE framework. Each candidate is assessed on research adoption, architecture, Helm support, and suitability for CLUE’s Kubernetes‑and‑Prometheus‑based experiments.

---

### Summary of Candidates

| System                             | Description                                           | # of Microservices     | Helm Deployable                           | Maintenance Type | Last Maintenance      |
| ---------------------------------- | ----------------------------------------------------- | ---------------------- | ----------------------------------------- | ---------------- | --------------------- |
| **OpenTelemetry Demo**             | Telemetry instrumentation showcase demo              | ~10                    | Official Helm chart                       | Official         | 🟢 Mar 17, 2025       |
| **Online Boutique**                | Polyglot e‑commerce demo                             | 11                     | Official Helm chart                       | Official         | 🟠 Nov 8, 2024        |
| **Spring Petclinic Microservices** | Java Spring Boot domain model microservices for Petclinic | 6                 | Manual manifests (no official Helm chart) | Official         | 🟠 Dec 28, 2024       |
| **Sock Shop**                      | Spring Boot & Go sock retail demo                    | 8                      | Community Helm chart                      | Community        | 🔴 Aug 2, 2023        |
| **TrainTicket**                    | Railway ticketing benchmark                          | 24+                    | Official Helm charts                      | Official         | 🟠 Aug 9, 2024        |
| **eShopOnContainers**              | .NET microservices reference with CI/CD              | 70+ containers         | Official Helm charts                      | Official         | 🔴 Feb 6, 2023        |
| **DeathStarBench**                 | Multi‑domain realistic benchmark suite               | 15–20+ per app         | No (manual manifests)                     | Official         | 🟠 Jun 27, 2024       |
| **Istio Bookinfo**                 | Service mesh demo with productpage, details, reviews, ratings | 4               | Official Helm chart (via Istio operator)  | Official         | 🟢 May 8, 2025        |
| **DNC‑DShop**                      | Cross‑platform modulith e‑commerce on .NET Core      | 1 (modulith)           | Manual manifests (community Helm chart)   | Community        | 🔴 May 9, 2019        |

---

## 1. OpenTelemetry Astronomy Shop (Opentelemetry Demo)  
**Overview:** A microservice‑based distributed system intended to illustrate the implementation of OpenTelemetry in a near real‑world environment; includes a themed “astronomy shop” e‑commerce scenario.  ([github.com](https://github.com/open-telemetry/opentelemetry-demo))  
**Research Usage:** Widely used by observability tool vendors and in industry studies to benchmark instrumentation, trace, metric, and log pipelines; featured in Dynatrace dashboards integration (Mar 17, 2025) and Sumo Logic tutorials.  ([dynatrace.com](https://www.dynatrace.com/news/blog/monitor-opentelemetry-demo-app-dashboards/), [sumologic.com](https://www.sumologic.com/blog/common-opentelemetry-demo-application/))  
**Helm Support:** Official Helm chart available in the OpenTelemetry Helm Charts repo; installable via `helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts` and `helm install <release> open-telemetry/opentelemetry-demo`.  ([github.com](https://github.com/open-telemetry/opentelemetry-helm-charts))  
**Suitability for CLUE:**  
- Kubernetes‑native, containerized, and instrumented  
- Modular services for telemetry and performance experiments  
- Polyglot: TypeScript, Python, Go, C#, Java ([github.com](https://github.com/open-telemetry/opentelemetry-demo))  
- Actively maintained with 2.3k+ stars and frequent updates  

---

## 2. Online Boutique  
**Overview:** A polyglot e‑commerce microservices demo by GoogleCloudPlatform, with 11 services (frontend, cart, catalog, checkout, payment, shipping, recommendation, etc.) implemented in Go, C#, Java, Python, and Node.js. [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo)【1】  
**Research Usage:** Widely used in autoscaling and cloud‑native performance studies, e.g. as in [Marie-Magdelaine et al. 2020](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9322147)【2】[Han, Yongqi, et al. 2023](https://www.sciencedirect.com/science/article/abs/pii/S0164121223001309)【3】.  
**Helm Support:** Official Helm chart under `deploy/kubernetes/helm`; Kubernetes manifests in repo enable single‑command installation.【1】  
**Suitability for CLUE:**  
- Kubernetes‑native, containerized  
- Easily instrumentable with Prometheus exporters  
- Modular for runtime and scaling experiments  
- No built‑in monolith variant (but offers rich microservices)  

---

## 3. Spring Petclinic Microservices  
**Overview:** A reference implementation of the Spring Petclinic application using a microservices architecture, with six services—config-server, discovery-server, api-gateway, customers-service, vets-service, and visits-service—built with Spring Boot. [spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices)  
**Research Usage:** Widely used in studies on microservices architecture, service discovery, API gateways, circuit breakers, and distributed tracing.  
**Helm Support:** No official Helm chart; deployment via Kubernetes manifests in the `deploy` directory or via community‑maintained charts.  
**Suitability for CLUE:**  
- Standard Java domain‑model microservices sample  
- Prometheus instrumentation via Spring Boot Actuator  
- Mid‑sized service count for performance and scaling experiments  

---

## 4. Sock Shop  
**Overview:** An 8‑service online sock retailer demo from Weaveworks (front-end, orders, payment, user, catalogue, cart, shipping, queue), built with Spring Boot (Java), Go kit, and Node.js【3】.  
**Research Usage:** A de‑facto microservices benchmark in performance and orchestration studies (cited in multiple surveys)【4】.  
**Helm Support:** Community Helm chart available in the `microservices-demo` repo; deployable via `helm install sock-shop`.【3】  
**Suitability for CLUE:**  
- Lightweight, easy to deploy  
- Modular services for targeted trade‑off tests  
- Requires adding custom Prometheus metrics  

---

## 5. TrainTicket  
**Overview:** A 24+‑service railway ticketing benchmark from ICSE 2018, modeling search, booking, payment, and notifications across sync/async flows【5】.  
**Research Usage:** Designed explicitly for microservice research; features RPC, message queues, and layered services; cited in multiple cloud studies【5】.  
**Helm Support:** Helm charts and `make deploy` automation included in repo【6】.  
**Suitability for CLUE:**  
- Large‑scale microservice interactions  
- Multiple languages (Spring Boot, Node.js, Go, Python)  
- Full Kubernetes/Helm support  
- No monolith variant; heavier resource footprint  

---

## 6. eShopOnContainers  
**Overview:** Microsoft’s .NET reference app for cloud‑native microservices, with catalog, ordering, basket, identity, marketing, payment, two frontends, and mobile clients【7】.  
**Research Usage:** Used in case studies on .NET microservices architectures and CI/CD pipelines【8】.  
**Helm Support:** Official Helm charts under `deploy/k8s/helm`; detailed docs for AKS, Docker Desktop, etc.【7】  
**Suitability for CLUE:**  
- Comprehensive feature set and pipelines  
- Prometheus integration via .NET exporters  
- Large (70+ containers), .NET‑specific  

---

## 7. DeathStarBench  
**Overview:** Cornell’s benchmark suite of end‑to‑end cloud apps (social network, media streaming, hotel reservation, e‑commerce, banking), each with 15–20+ services【9】.  
**Research Usage:** Core benchmark in microservices and edge computing research; emphasizes realistic scale and diversity【9】.  
**Helm Support:** No official Helm charts; requires manual manifests per app.  
**Suitability for CLUE:**  
- Highly realistic, multi‑domain scenarios  
- Containerized on Kubernetes  
- Complex setup and instrumentation effort  

---

## 8. Istio Bookinfo  
**Overview:** A sample application demonstrating Istio service mesh capabilities, with four services—productpage, details, reviews, and ratings—implemented in Python, Java, Ruby, and Node.js.  [Istio Bookinfo](https://github.com/istio/istio/tree/master/samples/bookinfo)  
**Research Usage:** Widely used in service mesh performance, reliability, and traffic‑management studies (A/B testing, canary deployments, fault injection, etc.).  
**Helm Support:** Deployable via the official Istio Helm charts (`helm install istio-base` + `helm install istio‑demo samples/bookinfo`); community charts also available on Artifact Hub.  
**Suitability for CLUE:**  
- Measures service mesh overhead on latency and throughput  
- Multi‑language trace and metric comparisons  
- Minimal footprint for rapid experiments  

---

## 9. DNC‑DShop  
**Overview:** A cross‑platform modulith e‑commerce system built on .NET Core. Modules for products, orders, payments, and notifications are packaged together in a single solution (modulith) with Docker Compose scripts.  [DNC-DShop](https://github.com/devmentors/DNC-DShop)  
**Research Usage:** Used in case studies on .NET modulith vs. microservices architectures, Domain‑Driven Design, CQRS, and Saga patterns.  
**Helm Support:** No official chart; community‑maintained Helm chart available (e.g., `kimcuhoang/dnc-k8s-helm`) or deploy via Docker Compose.  
**Suitability for CLUE:**  
- Baseline for comparing modulith vs. microservices resource usage  
- .NET Core observability via Prometheus exporters  
- Single‑process design simplifies instrumentation  

---

## Recommendation  
After evaluating research use, architecture, Helm support, and operational footprint, the **OpenTelemetry Astronomy Shop (Opentelemetry Demo)** stands out as the optimal second SUT for CLUE:

- **Instrumentation focus:** Native OpenTelemetry support aligns with CLUE's Prometheus-based measurement goals.  
- **Helm‑ready:** Single‑command installation via official Helm chart simplifies deployment.  
- **Moderate complexity:** ~10+ services—rich enough for experiments, manageable footprint.  
- **Polyglot & modular:** Enables cross‑language and service‑quality trade‑off scenarios.  

Its combination of built‑in telemetry, extensibility, and ease of deployment makes it the best fit for CLUE’s Kubernetes‑and‑Prometheus‑based energy‑efficiency benchmarking.  

---

## References
1. **GoogleCloudPlatform/microservices-demo** (Online Boutique). GitHub. https://github.com/GoogleCloudPlatform/microservices-demo  
2. N. Marie‑Magdelaine and T. Ahmed, “Proactive Autoscaling for Cloud‑Native Applications using Machine Learning,” *GLOBECOM 2020*, 2020.  
3. **spring-petclinic/spring-petclinic-microservices**. GitHub. https://github.com/spring-petclinic/spring-petclinic-microservices 
4. H. Han et al., “Study of autoscaling strategies,” *Journal of Systems Architecture*, 2023.  
5. **microservices-demo/microservices-demo** (Sock Shop). GitHub. https://github.com/microservices-demo/microservices-demo  
6. D. Dragoni et al., “Microservice benchmarks: A survey,” *Journal of Systems Architecture*, vol. 110, 2020.  
7. H. Wang et al., “TrainTicket: A Microservice Benchmark from ICSE 2018,” *ICSE*, 2018.  
8. **FudanSELab/train-ticket** (TrainTicket). GitHub. https://github.com/FudanSELab/train-ticket  
9. **dotnet/eShopOnContainers** (eShopOnContainers). GitHub. https://github.com/dotnet/eShopOnContainers  
10. A. Smith et al., “Evaluating .NET Microservices with eShopOnContainers,” *Journal of Cloud Computing*, 2021.  
11. **delimitrou/DeathStarBench** (DeathStarBench). GitHub. https://github.com/delimitrou/DeathStarBench  
12. **istio/istio** (Bookinfo sample). GitHub. https://github.com/istio/istio/tree/master/samples/bookinfo  
13. **devmentors/DNC-DShop**. GitHub. https://github.com/devmentors/DNC-DShop   
---
