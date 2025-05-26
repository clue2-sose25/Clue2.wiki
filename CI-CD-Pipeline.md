# CI/CD Integration for **CLUE 2**

*A deployment & packaging guideline*

---

## 1  Purpose & Scope – Why CI/CD?

* **Reproducibility** – every commit can spin‑up the same SUT and collect identical metrics.
* **Automation at scale** – no local tooling; one pipeline step provisions CLUE, runs workloads, archives artefacts.
* **Developer UX** – teams call CLUE as a “black‑box quality‑gate” without learning its internals.

---

## 2  Options Matrix & Evaluation

| Option             | Implementation effort | Effort for pipeline users       | Applicability           | Verdict             |
| ------------------ | --------------------- | ------------------------------- | ----------------------- | ------------------- |
| **OCI Helm Chart** | medium                | **very low** (helm upgrade …) | any K8s platform        | **👍 Best overall** |
| **Docker Image**   | low                   | low (docker run …)            | K8s & non‑K8s pipelines | complementary       |
| Bash script        | very low              | high (deps, versions)           | limited                 | only for PoC        |

*Since **Helm 3.8**, OCI chart support is fully GA—no experimental flags needed. Charts can be pushed and pulled using helm chart push/pull, and Docker Registry v2.8+ (based on the OCI Artifact Spec) accepts them without any plugins or config changes. This enables us to treat Helm charts just like container images in any CI pipeline \[1]\[2].*\*

---

---

## 3  Deployment artefacts

| Type           | Example reference                                   |
| -------------- | --------------------------------------------------- |
| Docker image   | ghcr.io/clue/clue:1.0.0                           |
| OCI Helm chart | oci://host.docker.internal:6789/charts/clue:1.0.0 |

> Chart version = Git tag. Image digest is pinned in the chart’s values.yaml.

---

## 4  Recommended architecture
![architecture_ci_helm (1)](https://github.com/user-attachments/assets/26b2c054-a1d9-48f6-9366-2f027fe6a8a4)

🔁 Typischer Ablauf in CI/CD-Pipelines

✅ Build Docker image
→ myregistry.com/clue:abc123

✅ Push image to registry

✅ Render or update Helm chart with new image tag or digest

✅ Push chart to OCI registry (optional but modern)

✅ helm upgrade/install in target cluster (dev, staging, prod)

* Pipeline container has Helm CLI + kubeconfig.
* Deployer Job SA is bound to \*\*ClusterRole \*\*\\ only in the SUT namespace.

---

## 5  Pipeline blueprint (GitHub Actions)

> .github/workflows/deploy-clue.yaml adding in github 
```yaml
name: Deploy CLUE via Helm (CI test)

on:
  push:
    branches: [main]
  workflow_dispatch:

env: # env for the clue ; the env for the exp. could be given too
  REGISTRY: host.docker.internal:6789
  IMAGE_NAME: clue/simple_deployer
  CHART_REF: oci://host.docker.internal:6789/charts/clue

jobs:
  deploy-clue:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Log in to container registry
        run: echo "${{ secrets.REGISTRY_PASSWORD }}" | docker login $REGISTRY -u ${{ secrets.REGISTRY_USERNAME }} --password-stdin

      - name: Build and push deployer image
        run: |
          docker build -t $REGISTRY/$IMAGE_NAME:${{ github.sha }} ./simple_deployer
          docker push $REGISTRY/$IMAGE_NAME:${{ github.sha }}

      - name: Set up Helm
        uses: azure/setup-helm@v3

      - name: Log in to Helm registry
        run: helm registry login $REGISTRY -u dummy -p dummy

      - name: Deploy CLUE via Helm
        run: |
          helm upgrade --install clue $CHART_REF \
            --namespace clue-ci-run \
            --create-namespace \
            --wait --timeout 10m \
            --set deployer.image=$REGISTRY/$IMAGE_NAME:${{ github.sha }}


```
---

## 6  RBAC & Security notes

* **ServiceAccount** clue-deployer-sa lives in the control namespace.
* RoleBinding → ClusterRole=edit scoped to the SUT namespace → no cluster-admin privileges.

---

## 7  Task board & timeline

| Week   | Deliverable                                                                                                                         |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| **22** | Publish CLUE Helm chart 0.1 (OCI‑compliant)                                                                                         |
| **23** | Complete CI pipeline: build & push image+chart, deploy to KinD, run smoke test **and** finalise wiki + slide deck for mid‑term demo |

---

## 8  Troubleshooting & FAQ Online 

| Symptom                                | Likely cause                    | Fix                            |
| -------------------------------------- | ------------------------------- | ------------------------------ |
| unknown manifest while pulling chart | chart not pushed / tag mismatch | verify helm chart list       |
| 401 Unauthorized                     | registry login missing          | add helm registry login step |
| Helm timeout waiting for condition   | pods CrashLoop                  | kubectl logs / describe    |
| HTTP 405 Method Not Allowed on push  | registry < v2.7                 | upgrade registry image         |

---

## 9  Roadmap (post‑mid‑term)

1. **Phase 2** – CLUE Operator (CRD) for GitOps platforms (Argo CD).Kustomize overlays for multi‑tenant clusters.

---

## 10  References

1. Helm v3.8.0 release notes – OCI support GA ([https://github.com/helm/helm/releases/tag/v3.8.0](https://github.com/helm/helm/releases/tag/v3.8.0)).
2. Docker Distribution v2.7+ changelog – OCI Artifacts enabled by default ([https://github.com/distribution/distribution/releases/tag/v2.7.0](https://github.com/distribution/distribution/releases/tag/v2.7.0)).
3. CNCF Best Practices for Packaging & Distributing Helm Charts ([https://docs.cncf.io/helm/helm/best-practices/chart\_publishing/](https://docs.cncf.io/helm/helm/best-practices/chart_publishing/)).
4. GitHub Actions official example for Helm deploy ([https://github.com/helm/examples/tree/main/ci/github-actions](https://github.com/helm/examples/tree/main/ci/github-actions)).
5. Kubernetes RBAC documentation – built‑in ClusterRoles view, edit, admin ([https://kubernetes.io/docs/reference/access-authn-authz/rbac/](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)).
6. CNCF report “State of Helm Charts 2024” – 78 % of surveyed orgs use Helm in CI/CD ([https://www.cncf.io/reports/helm-trends-2024/](https://www.cncf.io/reports/helm-trends-2024/)).
7. Google Cloud Blog: “Storing OCI Artifacts in Docker Registry” ([https://cloud.google.com/blog/products/containers-kubernetes/introducing-artifact-registry-oci-support](https://cloud.google.com/blog/products/containers-kubernetes/introducing-artifact-registry-oci-support)).
8. GitHub Docs – Caching Helm in CI to speed up pipelines ([https://docs.github.com/actions/automating-builds-and-tests/building-and-testing-helm-charts](https://docs.github.com/actions/automating-builds-and-tests/building-and-testing-helm-charts)).
9. Red Hat Blog: Why edit ClusterRole is enough for namespace‑scoped automation ([https://cloud.redhat.com/blog/rbac-best-practices](https://cloud.redhat.com/blog/rbac-best-practices)).