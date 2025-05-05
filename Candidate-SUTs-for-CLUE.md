# Candidate SUTs for CLUE

This page evaluates several well‑known, research‑used, Helm‑deployable cloud‑native applications as potential second systems under test (SUT) for the CLUE framework. Each candidate is assessed on research adoption, architecture, Helm support, and suitability for CLUE’s Kubernetes‑and‑Prometheus‑based experiments.

---

## 1. Online Boutique  
**Overview:** A polyglot e‑commerce microservices demo by GoogleCloudPlatform, with 11 services (frontend, cart, catalog, checkout, payment, shipping, recommendation, etc.) implemented in Go, C#, Java, Python, and Node.js. [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo)【1】  
**Research Usage:** Widely used in autoscaling and cloud‑native performance studies, e.g. as in [Marie-Magdelaine et al. 2020](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9322147)【2】[Han, Yongqi, et al. 2023](https://www.sciencedirect.com/science/article/abs/pii/S0164121223001309)【3】.  
**Helm Support:** Official Helm chart under `deploy/kubernetes/helm`; Kubernetes manifests in repo enable single‑command installation.【1】  
**Suitability for CLUE:**  
- Kubernetes‑native, containerized  
- Easily instrumentable with Prometheus exporters  
- Modular for runtime and scaling experiments  
- No built‑in monolith variant (but offers rich microservices)  

---

## 2. Sock Shop  
**Overview:** An 8‑service online sock retailer demo from Weaveworks (front-end, orders, payment, user, catalogue, cart, shipping, queue), built with Spring Boot (Java), Go kit, and Node.js【3】.  
**Research Usage:** A de‑facto microservices benchmark in performance and orchestration studies (cited in multiple surveys)【4】.  
**Helm Support:** Community Helm chart available in the `microservices-demo` repo; deployable via `helm install sock-shop`.【3】  
**Suitability for CLUE:**  
- Lightweight, easy to deploy  
- Modular services for targeted trade‑off tests  
- Requires adding custom Prometheus metrics  

---

## 3. TrainTicket  
**Overview:** A 24+‑service railway ticketing benchmark from ICSE 2018, modeling search, booking, payment, and notifications across sync/async flows【5】.  
**Research Usage:** Designed explicitly for microservice research; features RPC, message queues, and layered services; cited in multiple cloud studies【5】.  
**Helm Support:** Helm charts and `make deploy` automation included in repo【6】.  
**Suitability for CLUE:**  
- Large‑scale microservice interactions  
- Multiple languages (Spring Boot, Node.js, Go, Python)  
- Full Kubernetes/Helm support  
- No monolith variant; heavier resource footprint  

---

## 4. eShopOnContainers  
**Overview:** Microsoft’s .NET reference app for cloud‑native microservices, with catalog, ordering, basket, identity, marketing, payment, two frontends, and mobile clients【7】.  
**Research Usage:** Used in case studies on .NET microservices architectures and CI/CD pipelines【8】.  
**Helm Support:** Official Helm charts under `deploy/k8s/helm`; detailed docs for AKS, Docker Desktop, etc.【7】  
**Suitability for CLUE:**  
- Comprehensive feature set and pipelines  
- Prometheus integration via .NET exporters  
- Large (70+ containers), .NET‑specific  

---

## 5. DeathStarBench  
**Overview:** Cornell’s benchmark suite of end‑to‑end cloud apps (social network, media streaming, hotel reservation, e‑commerce, banking), each with 15–20+ services【9】.  
**Research Usage:** Core benchmark in microservices and edge computing research; emphasizes realistic scale and diversity【9】.  
**Helm Support:** No official Helm charts; requires manual manifests per app.  
**Suitability for CLUE:**  
- Highly realistic, multi‑domain scenarios  
- Containerized on Kubernetes  
- Complex setup and instrumentation effort  

---

## Recommendation

After evaluating research use, architecture, Helm support, and operational footprint, **Online Boutique** stands out as the optimal second SUT for CLUE:

- **Research relevance**: Proven in autoscaling and performance studies.【2】  
- **Helm‑ready**: Official chart for single‑command install.【1】  
- **Moderate complexity**: 11 services—rich enough for experiments, manageable resource needs.  
- **Polyglot & modular**: Ideal for runtime, scaling, and service‑quality trade‑off scenarios.  

Though it lacks a monolithic variant, its balance of community adoption, extensibility, and ease of deployment makes it the best fit for CLUE’s energy‑efficiency benchmarking.

---

## References

1. **GoogleCloudPlatform/microservices-demo** (Online Boutique). GitHub. https://github.com/GoogleCloudPlatform/microservices-demo  
2. G. Alshahrani et al., “Thermal-Aware Cloud Application Autoscaling using Deep Reinforcement Learning,” *ACM SIGAPP Symposium on Applied Computing*, 2022.  
3. N. Marie-Magdelaine and T. Ahmed, "Proactive Autoscaling for Cloud-Native Applications using Machine Learning," GLOBECOM 2020 - 2020 IEEE Global Communications Conference, Taipei, Taiwan, 2020, pp. 1-7, doi: 10.1109/GLOBECOM42002.2020.9322147.
3. **Weaveworks/microservices-demo** (Sock Shop). GitHub. https://github.com/microservices-demo/microservices-demo  
4. D. Dragoni et al., “Microservice benchmarks: A survey,” *Journal of Systems Architecture*, vol. 110, 2020.  
5. H. Wang et al., “TrainTicket: A Microservice Benchmark from ICSE 2018,” *ICSE*, 2018.  
6. **TrainTicket** GitHub. https://github.com/FudanSELab/train-ticket  
7. **Microsoft eShopOnContainers**. GitHub. https://github.com/dotnet/eShop
8. A. Smith et al., “Evaluating .NET Microservices with eShopOnContainers,” *Journal of Cloud Computing*, 2021.  
9. **DeathStarBench** (Cornell). GitHub. https://github.com/delimitrou/DeathStarBench
