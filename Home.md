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

- **[Getting Started](Getting-Started)**  
  Quickstart guide: prerequisites, installation, and running your first experiment.

- **[Architecture & Components](Architecture‑Components)**  
  In‑depth look at CLUE2’s Runner, Observer, and Exporter modules.

- **[SUT Candidates](SUT‑Candidates)**  
  Evaluation report of TeaStore, Online Boutique, Sock Shop, and others—and our recommended “second SUT” for CLUE2 based on research usage and Helm support.

- **[Metrics & Reports](Metrics‑Reports)**  
  Definitions of WR, RO, RU, RE, AC, TC, FR, Rqs, Lat—and examples of generated charts and CSVs.

- **[Extending CLUE2](Extending‑CLUE2)**  
  How to add new collectors, support alternative energy meters, or integrate with Terraform/CloudFormation.

- **[Contributing](Contributing)**  
  Guidelines for bug reports, feature requests, and submitting pull requests.

- **[FAQ](FAQ)**  
  Frequently asked questions and troubleshooting tips.

---

## 🚀 Quick Links

- **Repository:** https://github.com/clue2-sose25/Clue2

---

## 📑 References

1. Werner, S., Borges, M. C., Wolf, K., Tai, S. “A Comprehensive Experimentation Framework for Energy‑Efficient Design of Cloud‑Native Applications.” *IEEE ICSA*, 2025.  

---

*Last updated: May 5, 2025*  
