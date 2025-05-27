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





------
TBD:
CI/CD Pipeline Design with GitHub Actions
To automate the build, test, deployment, and execution of CLUE, we propose a GitHub Actions workflow that mirrors the CLUE process in stages: Pipeline Overview: The CI/CD workflow will have stages for building & testing, container image build, deployment to Kubernetes (via Helm), and CLUE execution & reporting. The goal is to automate CLUE as a single pipeline run: from code to deployed SUT to collected results. The design emphasizes clarity and maintainability by using standard GitHub Actions and Kubernetes practices.
1. Build & Test Stage – Build CLUE components and run tests
Actions: Use a job (on ubuntu-latest runner) to compile or lint the CLUE code and run any unit tests for the CLUE framework itself. For example:
Check out code (actions/checkout@v3).
Set up Python (if CLUE components are in Python) with actions/setup-python and install requirements.
Run test commands (e.g. pytest) to ensure CLUE’s own code (like any library functions in clue_builders or clue_deployer) passes its tests. (If the repository has tests, e.g. tests/services/test_clue_builder.py was hinted by a search result).
This stage ensures the CLUE codebase changes are sound before proceeding.


2. Container Build Stage – Build SUT Images using CLUE Builder
Actions: Utilize the CLUE builder logic (or Docker directly) to build all required container images for the SUT. In CI, this can be done with Docker since the GitHub runner can run docker commands. For each microservice of the SUT (as defined in sut_configs/<SUT>):
Build the Docker image and tag it for the CI’s registry (could be a local KinD registry or a remote registry like GHCR).
If using a local test cluster (KinD), configure a KinD cluster with an embedded registry so images don’t need an external push. We can leverage the helm/kind-action to set up a Kubernetes-in-Docker cluster. For example, setting with: registry: true starts a KinD cluster and a local Docker registry accessible at a known address
[github.com](https://github.com/helm/kind-action#:~:text=,registry%20registry_port%3A%205001%20registry_enable_delete%3A%20true)
. The action outputs an environment variable for the registry (e.g. LOCAL_REGISTRY URL) that we can use in subsequent steps
[github.com](https://github.com/helm/kind-action#:~:text=This%20will%20configure%20the%20cluster,steps.kind.outputs.LOCAL_REGISTRY)
.
Use Docker to build images and push to the local registry. For instance:


```yaml
- name: Create KinD cluster with registry
  id: kind
  uses: helm/kind-action@v1
  with:
    registry: true        # start local registry accessible from cluster
    registry_name: kind-registry
    registry_port: 5000

- name: Build and push SUT images
  env:
    REGISTRY: ${{ steps.kind.outputs.LOCAL_REGISTRY }}
  run: |
    docker build -t $REGISTRY/teastore-webui:latest path/to/teastore/webui
    docker push $REGISTRY/teastore-webui:latest
    # ...repeat for other microservices...
```


In this step, all SUT service images (and possibly CLUE’s own images, if any) are built and stored. By using a local cluster + registry in CI, we avoid external dependencies and speed up image availability (the cluster can pull from the local registry on the runner)
[github.com](https://github.com/helm/kind-action#:~:text=This%20will%20configure%20the%20cluster,steps.kind.outputs.LOCAL_REGISTRY)
. (In a production scenario, images could instead be pushed to a remote registry like Docker Hub or GHCR, and the cluster would pull from there. For CI simplicity, we use KinD’s local registry.)


3. Deployment Stage – Deploy SUT and CLUE components to Kubernetes via Helm
Actions: With images ready, deploy everything using Helm charts. We will create Helm charts for the SUT and for CLUE (see the next section for details). The CI pipeline will:
Set up Helm on the runner (using an action like azure/setup-helm@v3 to install Helm CLI).
Apply the Helm charts to the cluster. For example:
Deploy the SUT: helm upgrade --install sut-release ./charts/teastore -n teastore --create-namespace --wait --set image.registry=${{ steps.kind.outputs.LOCAL_REGISTRY }} --set image.tag=latest – This will install the SUT’s Kubernetes resources (deployments, services, etc.), using the images we built. The --wait flag ensures the command waits until pods are running.
Deploy CLUE components: helm upgrade --install clue-release ./charts/clue -n teastore --wait – This deploys any CLUE-specific components into the same namespace (e.g. the monitoring agent, data collectors, etc.). In our design, the CLUE chart may include a Kubernetes Job to execute the actual test (workload generator) once everything else is up.
At this point, all necessary components are running in the KinD cluster just as they would in a real environment, orchestrated by Helm. Using Helm in CI/CD provides a consistent and reproducible deployment of the complex stack (packaging all components in versioned charts)
[circleci.com](https://circleci.com/blog/helm-deployment-to-kubernetes/#:~:text=Helm%20is%20a%20package%20manager,to%20delete%20an%20application%20entirely)
, and allows easy parameterization (like switching SUTs or using different image tags via --set flags).
4. CLUE Execution & Analysis Stage – Run the workload and collect results
Actions: Once deployed, we trigger the CLUE “run” (if not already triggered as part of deployment):
If the CLUE Helm chart is designed to automatically start the workload (for example, by creating a Kubernetes Job or using Helm test hooks to run a load generator), then this step may simply involve waiting for that job to finish. Helm charts can include a helm test hook: for instance, a Job defined under a Chart’s templates/tests/ directory that runs after install
[twistersfury.medium.com](https://twistersfury.medium.com/ci-cd-automation-helm-charts-in-github-actions-with-kind-and-self-signed-certificates-9a4eb4701feb#:~:text=Something%20interesting%20I%20have%20seen,even%20can%20go%20so%20far%E2%80%A6)
. We could leverage that so that helm test clue-release runs the CLUE workload job. The pipeline can execute helm test and capture its output.
Alternatively, we might run a separate script or command: e.g. use kubectl via GitHub Action to run a predefined Kubernetes Job that executes the CLUE workload scenario. This job would likely call the same logic as clue_deployer/main.py but now encapsulated in the cluster. For example: kubectl create job run-clue --image=myregistry/clue-runner:latest ... if we containerize the runner.
Monitoring & Logs: During execution, CLUE’s monitoring (PSC agent, etc.) collects data. The pipeline can retrieve logs or results after completion. For instance, if CLUE outputs a results file or ConfigMap, the pipeline can kubectl cp or kubectl get that artifact. This could be performance metrics, energy consumption data, etc., which might later be uploaded as a pipeline artifact.
Finally, tear down or keep the environment as needed. In CI, once tests pass or fail, the KinD cluster can be destroyed (the helm/kind-action ensures cleanup after the job). In a staging environment, the deployment might persist for manual inspection.
Workflow Example: Below is an outline of the GitHub Actions workflow combining the above steps (simplified for brevity):
```yaml
name: CI-CD-CLUE
on: [push]
jobs:
  build-test-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      - name: Install deps & run tests
        run: |
          pip install -r requirements.txt
          pytest  # Run CLUE unit tests

      - name: Start KinD cluster (with local registry)
        id: kind
        uses: helm/kind-action@v1
        with:
          version: v0.20.0    # Kind version
          registry: true
          registry_name: kind-registry
          registry_port: 5000
      # kind-action outputs LOCAL_REGISTRY (e.g., localhost:5000) for use below:contentReference[oaicite:15]{index=15}

      - name: Build and push SUT images
        env:
          REGISTRY: ${{ steps.kind.outputs.LOCAL_REGISTRY }}
        run: |
          docker build -t $REGISTRY/teastore-webui:latest ./TeaStore/WebUI
          docker push $REGISTRY/teastore-webui:latest
          # ... build/push other microservices ...

      - name: Set up Helm
        uses: azure/setup-helm@v3
        with:
          version: v3.11.0

      - name: Deploy SUT via Helm
        run: |
          helm upgrade --install teastore charts/teastore \
               --namespace teastore --create-namespace --wait \
               --set registry=${{ steps.kind.outputs.LOCAL_REGISTRY }} \
               --set tag=latest

      - name: Deploy CLUE via Helm
        run: |
          helm upgrade --install clue charts/clue \
               --namespace teastore --wait 

      - name: Run CLUE test and gather results
        run: |
          # Option 1: If using helm tests:
          helm test clue --namespace teastore --logs
          # Option 2: Run a script or job to execute workload:
          # kubectl create -n teastore -f workload-job.yaml && kubectl wait --for=condition=complete job/workload -n teastore
          # kubectl logs job/workload -n teastore > clue_results.log
```
Each step is designed to be clear and declarative, using standard actions for setup. By integrating a KinD cluster in CI, we mimic a production Kubernetes environment within the pipeline, allowing us to deploy and run CLUE fully automated. This means the entire CLUE process (build → deploy → run → report) can execute as a single CI/CD pipeline step from the developer’s perspective: simply running the GitHub Actions workflow triggers CLUE end-to-end. Rationale: Packaging the CLUE deployment in a CI pipeline ensures consistent environments and results. Docker and Kubernetes actions in CI allow the pipeline to be self-contained. (For instance, using Docker in CI provides a consistent build/test environment across pipelines
[sygitech.com](https://www.sygitech.com/blog/devops/role-of-docker-in-devops.html#:~:text=Docker%20fits%20right%20into%20the,Here%E2%80%99s%20how%20it%20helps)
.) Using Helm charts standardizes deployment: all components needed for CLUE can be encapsulated in version-controlled charts, making it easy to deploy/upgrade the whole stack together
[circleci.com](https://circleci.com/blog/helm-deployment-to-kubernetes/#:~:text=Helm%20is%20a%20package%20manager,to%20delete%20an%20application%20entirely)
. Finally, this approach is cross-platform for CI – any CI system with Docker/Kubernetes available can run similar steps (the concepts would translate to GitLab CI, Jenkins, etc., by running analogous scripts or using their plugins).
