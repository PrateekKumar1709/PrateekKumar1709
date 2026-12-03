<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Prateek Kumar. AI infrastructure engineer. GPU platforms. Distributed inference. Built with an upstream mindset. Staff Software Engineer, AMD. llm-d contributor. New York.">
  </picture>
</p>

Staff Software Engineer at AMD, building GPU platforms and distributed inference systems. I bring hands-on systems depth, end-to-end ownership, and an upstream mindset.

Distributed inference connects request routing, prefill and decode GPUs, RDMA, Kubernetes autoscaling, and peer-to-peer model caching.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/about-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/about-dark.svg">
    <img src="assets/about-light.svg" width="100%" alt="Serving systems: Routing, KV-cache movement, and model delivery. GPU platforms: Kubernetes, scheduling, and elastic capacity. Shared engineering: Reusable interfaces, operability, and upstream collaboration.">
  </picture>
</p>

<br>

## <img src="assets/icon-work.svg" width="22" height="22" align="absmiddle" alt=""> Selected work

<p align="center">
  <a href="https://llm-d.ai/blog/end-to-end-and-fine-grained-tracing-in-llm-d"><picture><source media="(max-width: 600px)" srcset="assets/card-tracing-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/card-tracing-dark.svg"><img src="assets/card-tracing-light.svg" width="32%" alt="Tracing the request path. Co-authored the llm-d tracing article and added OpenTelemetry tracing to the llm-d coordinator in Go."></picture></a>
  <a href="https://llm-d.ai/blog/serving-long-context-workloads-with-llm-d-and-mori"><picture><source media="(max-width: 600px)" srcset="assets/card-mori-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/card-mori-dark.svg"><img src="assets/card-mori-light.svg" width="32%" alt="Long-context serving with MoRI. Co-authored the llm-d and MoRI study of P/D disaggregation and expert parallelism for long context on AMD MI355X GPUs."></picture></a>
  <a href="https://github.com/llm-d/llm-d-infra/pull/243"><picture><source media="(max-width: 600px)" srcset="assets/card-nightly-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/card-nightly-dark.svg"><img src="assets/card-nightly-light.svg" width="32%" alt="Nightly tests on AMD GPUs. Added the reusable nightly e2e workflow for the AMD ROCm cluster and the WVA and KEDA + EPP nightlies."></picture></a>
</p>

<br>

## <img src="assets/icon-opensource.svg" width="22" height="22" align="absmiddle" alt=""> Open source

**llm-d**: 11 merged pull requests across three repositories

<p align="center">
  <a href="https://github.com/llm-d/llm-d-router/pull/2975"><picture><source media="(max-width: 600px)" srcset="assets/pr-otel-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/pr-otel-dark.svg"><img src="assets/pr-otel-light.svg" width="100%" alt="Add OpenTelemetry tracing to the coordinator (Go). Tracing. llm-d-router #2975, merged."></picture></a>
  <a href="https://github.com/llm-d/llm-d-infra/pull/243"><picture><source media="(max-width: 600px)" srcset="assets/pr-nightly-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/pr-nightly-dark.svg"><img src="assets/pr-nightly-light.svg" width="100%" alt="Reusable nightly e2e workflow for the AMD ROCm cluster. Nightly CI. llm-d-infra #243, merged."></picture></a>
  <a href="https://github.com/llm-d/llm-d/pull/2467"><picture><source media="(max-width: 600px)" srcset="assets/pr-wva-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/pr-wva-dark.svg"><img src="assets/pr-wva-light.svg" width="100%" alt="AMD ROCm support for the Workload Variant Autoscaler nightly. Autoscaling CI. llm-d #2467, merged."></picture></a>
  <a href="https://github.com/llm-d/llm-d/pull/2469"><picture><source media="(max-width: 600px)" srcset="assets/pr-wvaflows-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/pr-wvaflows-dark.svg"><img src="assets/pr-wvaflows-light.svg" width="100%" alt="AMD ROCm WVA nightly workflows. Autoscaling CI. llm-d #2469, merged."></picture></a>
  <a href="https://github.com/llm-d/llm-d/pull/2583"><picture><source media="(max-width: 600px)" srcset="assets/pr-keda-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/pr-keda-dark.svg"><img src="assets/pr-keda-light.svg" width="100%" alt="AMD ROCm deploy script for the KEDA + EPP nightly. Autoscaling CI. llm-d #2583, merged."></picture></a>
  <a href="https://github.com/llm-d/llm-d/pull/2153"><picture><source media="(max-width: 600px)" srcset="assets/pr-cache-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/pr-cache-dark.svg"><img src="assets/pr-cache-light.svg" width="100%" alt="Persistent model cache component for AMD vLLM. Model serving. llm-d #2153, merged."></picture></a>
  <a href="https://github.com/llm-d/llm-d/pull/2310"><picture><source media="(max-width: 600px)" srcset="assets/pr-modelid-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/pr-modelid-dark.svg"><img src="assets/pr-modelid-light.svg" width="100%" alt="Match llm-d.ai/model-id to the served model name. Autoscaling. llm-d #2310, merged."></picture></a>
  <a href="https://github.com/llm-d/llm-d/pull/2309"><picture><source media="(max-width: 600px)" srcset="assets/pr-cert-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/pr-cert-dark.svg"><img src="assets/pr-cert-light.svg" width="100%" alt="Cover prometheus-operated in the Prometheus serving certificate. Monitoring. llm-d #2309, merged."></picture></a>
</p>

Plus three follow-up fixes and docs for the KEDA + EPP nightly: [#2659](https://github.com/llm-d/llm-d/pull/2659), [#2667](https://github.com/llm-d/llm-d/pull/2667), [#2707](https://github.com/llm-d/llm-d/pull/2707).

<details>
<summary><picture><source media="(max-width: 600px)" srcset="assets/toggle-upstream-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/toggle-upstream-dark.svg"><img src="assets/toggle-upstream-light.svg" width="93%" align="absmiddle" alt="Other upstream work: External Secrets Operator, OpenTelemetry Collector, Open Model Initiative, and more. Select to expand or collapse."></picture></summary>
<br>

Merged:

- External Secrets Operator: [values.schema.json generation for the Helm chart](https://github.com/external-secrets/external-secrets/pull/3774), [helm-docs version bump](https://github.com/external-secrets/external-secrets/pull/3806)
- OpenTelemetry Collector: [mdatagen replace option for the check-contrib target](https://github.com/open-telemetry/opentelemetry-collector/pull/11223)
- Open Model Initiative: [DCO sign-off pre-commit hook](https://github.com/Open-Model-Initiative/OMI-Data-Pipeline/pull/197), [API and database smoke tests](https://github.com/Open-Model-Initiative/OMI-Data-Pipeline/pull/30), [flake8 pipeline check](https://github.com/Open-Model-Initiative/OMI-Data-Pipeline/pull/28), [reset-postgres task fix](https://github.com/Open-Model-Initiative/OMI-Data-Pipeline/pull/27)

In review:

- Actions Runner Controller: [expose gha_available_jobs and gha_acquired_jobs listener metrics](https://github.com/actions/actions-runner-controller/pull/4430) (Go)
- Kubespray: [wrap the image pull command with a timeout to prevent indefinite hangs](https://github.com/kubernetes-sigs/kubespray/pull/13120)

Community:

- OpenGitOps (CNCF): member of the GitOps Patterns team and the content/security team

</details>

<br>

## <img src="assets/icon-writing.svg" width="22" height="22" align="absmiddle" alt=""> Writing

- [Seeing Through the Stack: End-to-End and Fine-Grained Tracing in llm-d](https://llm-d.ai/blog/end-to-end-and-fine-grained-tracing-in-llm-d) (llm-d blog, August 2026, co-author)
- [MoRI in llm-d: P/D Disaggregation and Expert Parallelism for Long Context with GLM-5.3 on MI355X](https://llm-d.ai/blog/serving-long-context-workloads-with-llm-d-and-mori) (llm-d blog, November 2026, co-author)

<details>
<summary><picture><source media="(max-width: 600px)" srcset="assets/toggle-writing-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/toggle-writing-dark.svg"><img src="assets/toggle-writing-light.svg" width="93%" align="absmiddle" alt="CNCF whitepaper initiatives and earlier writing: Sustainable AI, scheduling for cloud native AI, GitOps secrets, and tutorials. Select to expand or collapse."></picture></summary>
<br>

I contribute to ongoing community work on:

- **[Foundations & Framework for Sustainable AI in Cloud-Native Environments](https://github.com/cncf/toc/issues/1675)**
- **Scheduling for Cloud Native AI**
- **Secrets Management in GitOps**

Earlier tutorials cover **External Secrets Operator, Vault, Argo CD, KEDA, buildpacks, and vClusters**. Browse [my LinkedIn articles and activity](https://www.linkedin.com/in/prateek1709/recent-activity/articles/).

</details>

<br>

## <img src="assets/icon-projects.svg" width="22" height="22" align="absmiddle" alt=""> Side projects

- [cloak](https://github.com/PrateekKumar1709/cloak): a local PII firewall for cloud models, powered by Lemonade (Go)
- [policyguard](https://github.com/PrateekKumar1709/policyguard): a security and governance MCP server for AI agent deployments (Python)

<br>

## <img src="assets/icon-toolkit.svg" width="22" height="22" align="absmiddle" alt=""> Technical toolkit

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/toolkit-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/toolkit-dark.svg">
    <img src="assets/toolkit-light.svg" width="100%" alt="Inference and serving: llm-d, vLLM, KServe, ROCm, MoRI, RDMA. GPU platforms and delivery: Kubernetes, Dragonfly, KEDA, Kueue, Argo CD, Terraform, Helm. Observability, data, and cloud: OpenTelemetry, Prometheus, Grafana, Kafka, OpenSearch, AWS. Code: Go, Python, Java.">
  </picture>
</p>

<br>

## <img src="assets/icon-next.svg" width="22" height="22" align="absmiddle" alt=""> What I'm exploring next

- **GPU scheduling:** topology-aware placement, gang scheduling, and admission control with Kueue.
- **Inference elasticity:** workload-aware autoscaling, queueing, and capacity tradeoffs with KEDA and KServe.
- **Distributed serving:** KV-cache placement, prefill/decode separation, and the interaction between routing and RDMA transport.

<br>

## <img src="assets/icon-connect.svg" width="22" height="22" align="absmiddle" alt=""> Let's compare notes

Interested in **distributed inference, GPU platforms, model delivery, or cloud-native AI**? Find me on [LinkedIn](https://www.linkedin.com/in/prateek1709/) or in [upstream discussions](https://github.com/search?q=author%3APrateekKumar1709+is%3Aissue&type=issues).

[Medium](https://medium.com/@prateek17) | [Website](https://prateekkumar1709.github.io/portfolio-website/) | [Newsletter](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7194460474376114178)

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/footer-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
    <img src="assets/footer-light.svg" width="100%" alt="200 OK. Stream complete.">
  </picture>
</p>

<!-- Tool logos: Simple Icons (CC0), CNCF artwork, and the Kueue and llm-d project repositories. All trademarks belong to their respective owners. -->
