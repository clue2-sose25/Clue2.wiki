# CLUE2 Wiki Home

Welcome to the **CLUE2** (Cloud-native Sustainability Evaluator) Wiki

---

## 📖 Overview

**CLUE2** is an automated, extensible framework for end‑to‑end experimentation on Kubernetes‑based systems. It helps you:

- **Design & run** reproducible benchmarks  
- **Collect metrics** across all layers—from request throughput down to host energy  
- **Compare variants** (monolith vs. microservices, different runtimes, serverless, etc.)  
- **Generate reports** on sustainability and QoS trade‑offs  

Originally introduced in “A Comprehensive Experimentation Framework for Energy‑Efficient Design of Cloud‑Native Applications” by Werner *et al.* (ICSA 2025)¹, CLUE2 builds on these ideas and provides turnkey tooling and Helm‑based deployment.

---

## 🗂️ Wiki Navigation

- **Getting Started**  
  Quickstart guide: prerequisites, installation, and running your first experiment.

- **Architecture & Components**  
  In‑depth look at CLUE2’s Runner, Observer, and Exporter modules.

- **[SUT Candidates](https://github.com/clue2-sose25/Clue2/wiki/SUT%E2%80%90Candidates)** - Evaluation report of TeaStore, Online Boutique, Sock Shop, and others—and our recommended “second SUT” for CLUE2 based on research usage and Helm support.

- **[Metrics & Reports](https://github.com/clue2-sose25/Clue2/wiki/CLUE-Metrics)** - Definitions of metrics that were already in use under CLUE.

- **[Extended Metrics & Reports](https://github.com/clue2-sose25/Clue2/wiki/Additional-Metrics)** - Description of additional sustainability and performance metrics, along with research-informed indicators.

- **[Data Analysis and Plot Generation](https://github.com/clue2-sose25/Clue2/wiki/Data-Analysis-and-Plot-Generation)** - Which metrics are calculated and how does the automated plot generation work.

- **[Grafana Observability Stack](https://github.com/clue2-sose25/Clue2/wiki/Grafana-Observability-Stack)** - Introduction to Grafana and description of the metrics provided in the observability stack.

- **Extending CLUE2**  
  How to add new collectors, support alternative energy meters, or integrate with Terraform/CloudFormation.

- **Contributing**  
  Guidelines for bug reports, feature requests, and submitting pull requests.

- **FAQ**  
  Frequently asked questions and troubleshooting tips.

---

## 🚀 Quick Links

- **Repository:** https://github.com/clue2-sose25/Clue2

---

## 📑 References

1. Werner, S., Borges, M. C., Wolf, K., Tai, S. “A Comprehensive Experimentation Framework for Energy‑Efficient Design of Cloud‑Native Applications.” *IEEE ICSA*, 2025.  

---

*Last updated: May 15, 2025*  
