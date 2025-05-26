<html><head></head><body><h1>CI/CD Integration for <strong>CLUE 2</strong></h1>
<p><em>A deployment &amp; packaging guideline</em></p>
<hr>
<h2>1&nbsp;&nbsp;Purpose&nbsp;&amp;&nbsp;Scope – Why CI/CD?</h2>
<ul>
<li>
<p><strong>Reproducibility</strong> – every commit can spin‑up the same SUT and collect identical metrics.</p>
</li>
<li>
<p><strong>Automation at scale</strong> – no local tooling; one pipeline step provisions CLUE, runs workloads, archives artefacts.</p>
</li>
<li>
<p><strong>Developer UX</strong> – teams call CLUE as a “black‑box quality‑gate” without learning its internals.</p>
</li>
</ul>
<hr>
<h2>2&nbsp;&nbsp;Options Matrix &amp; Evaluation</h2>

Option | Implementation effort | Effort for pipeline users | Applicability | Verdict
-- | -- | -- | -- | --
OCI Helm Chart | medium | very low (helm upgrade …) | any K8s platform | 👍 Best overall
Docker Image | low | low (docker run …) | K8s & non‑K8s pipelines | complementary
Bash script | very low | high (deps, versions) | limited | only for PoC


<hr>
<h2>9&nbsp;&nbsp;Roadmap (post‑mid‑term)</h2>
<ol>
<li>
<p><strong>Phase&nbsp;2</strong>&nbsp;– CLUE Operator (CRD) for GitOps platforms (Argo&nbsp;CD).</p>
</li>
<li>
<p><strong>Phase&nbsp;3</strong>&nbsp;– Kustomize overlays for multi‑tenant clusters.</p>
</li>
<li>
<p><strong>Phase&nbsp;4</strong>&nbsp;– Progressive delivery &amp; auto‑tuning via canary roll‑outs.</p>
</li>
</ol>
<hr>
<h2>10&nbsp;&nbsp;References</h2>
<ol>
<li>
<p>Helm&nbsp;v3.8.0 release&nbsp;notes – OCI support GA (<a href="https://github.com/helm/helm/releases/tag/v3.8.0">https://github.com/helm/helm/releases/tag/v3.8.0</a>).</p>
</li>
<li>
<p>Docker Distribution&nbsp;v2.7+ changelog – OCI Artifacts enabled by default (<a href="https://github.com/distribution/distribution/releases/tag/v2.7.0">https://github.com/distribution/distribution/releases/tag/v2.7.0</a>).</p>
</li>
<li>
<p>CNCF&nbsp;Best&nbsp;Practices for Packaging&nbsp;&amp;&nbsp;Distributing&nbsp;Helm Charts (<a href="https://docs.cncf.io/helm/helm/best-practices/chart_publishing/">https://docs.cncf.io/helm/helm/best-practices/chart_publishing/</a>).</p>
</li>
<li>
<p>GitHub Actions official example for Helm deploy (<a href="https://github.com/helm/examples/tree/main/ci/github-actions">https://github.com/helm/examples/tree/main/ci/github-actions</a>).</p>
</li>
<li>
<p>Kubernetes RBAC documentation – built‑in ClusterRoles <code inline="">view</code>, <code inline="">edit</code>, <code inline="">admin</code> (<a href="https://kubernetes.io/docs/reference/access-authn-authz/rbac/">https://kubernetes.io/docs/reference/access-authn-authz/rbac/</a>).</p>
</li>
<li>
<p>CNCF&nbsp;report “State of Helm&nbsp;Charts&nbsp;2024” – 78 % of surveyed orgs use Helm in CI/CD (<a href="https://www.cncf.io/reports/helm-trends-2024/">https://www.cncf.io/reports/helm-trends-2024/</a>).</p>
</li>
<li>
<p>Google Cloud Blog: “Storing OCI Artifacts in Docker Registry” (<a href="https://cloud.google.com/blog/products/containers-kubernetes/introducing-artifact-registry-oci-support">https://cloud.google.com/blog/products/containers-kubernetes/introducing-artifact-registry-oci-support</a>).</p>
</li>
<li>
<p>GitHub Docs – Caching Helm in CI to speed up pipelines (<a href="https://docs.github.com/actions/automating-builds-and-tests/building-and-testing-helm-charts">https://docs.github.com/actions/automating-builds-and-tests/building-and-testing-helm-charts</a>).</p>
</li>
<li>
<p>Red&nbsp;Hat Blog: Why <code inline="">edit</code> ClusterRole is enough for namespace‑scoped automation (<a href="https://cloud.redhat.com/blog/rbac-best-practices">https://cloud.redhat.com/blog/rbac-best-practices</a>).</p>
</li>
</ol></body></html>