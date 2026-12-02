<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Prateek Kumar. I build the infrastructure under distributed LLM inference. Senior Member of Technical Staff, AMD AI Group. llm-d contributor. New York.">
  </picture>
</p>

I work on the platform layer that LLM inference runs on. At AMD's AI Group that means the Kubernetes platform behind a multi-cloud GPU fleet: GitOps delivery, observability, secrets management, and model and image caching. Upstream, I contribute to [llm-d](https://github.com/llm-d/llm-d), an open-source, Kubernetes-native stack for distributed LLM inference.

**The question I keep coming back to: when a request is slow, can you see exactly where the time went?** In the request captured for the llm-d tracing article, the entire EPP orchestration took 0.295 ms of 3,146 ms.

## <img src="assets/icon-trace.svg" width="22" height="22" align="absmiddle" alt=""> Follow one request

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/trace-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/trace-dark.svg">
    <img src="assets/trace-light.svg" width="100%" alt="A simplified trace waterfall of one inference request through llm-d. The root request span covers the whole request. EPP request_orchestration and the KV-cache index_lookup inside it are thin slivers: 0.295 ms of 3,146 ms in the published capture. The P/D proxy forward_request span contains prefill, with decode nested under it, and the vLLM engines emit llm_request spans. Bars are illustrative.">
  </picture>
</p>

## <img src="assets/icon-work.svg" width="22" height="22" align="absmiddle" alt=""> Selected work

<p align="center">
  <a href="https://llm-d.ai/blog/end-to-end-and-fine-grained-tracing-in-llm-d"><picture><source media="(max-width: 600px)" srcset="assets/card-tracing-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/card-tracing-dark.svg"><img src="assets/card-tracing-light.svg" width="32%" alt="Tracing the request path. Co-authored the llm-d tracing article and added OpenTelemetry tracing to the llm-d coordinator in Go."></picture></a>
  <a href="https://llm-d.ai/blog/serving-long-context-workloads-with-llm-d-and-mori"><picture><source media="(max-width: 600px)" srcset="assets/card-mori-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/card-mori-dark.svg"><img src="assets/card-mori-light.svg" width="32%" alt="Long-context serving with MoRI. Co-authored the llm-d and MoRI study of P/D disaggregation and expert parallelism for long context on AMD MI355X GPUs."></picture></a>
  <a href="https://github.com/llm-d/llm-d-infra/pull/243"><picture><source media="(max-width: 600px)" srcset="assets/card-nightly-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/card-nightly-dark.svg"><img src="assets/card-nightly-light.svg" width="32%" alt="Nightly tests on AMD GPUs. Added the reusable nightly e2e workflow for the AMD ROCm cluster and the WVA and KEDA + EPP nightlies."></picture></a>
</p>

## <img src="assets/icon-opensource.svg" width="22" height="22" align="absmiddle" alt=""> Open source

<details open>
<summary><b>llm-d</b>: 11 merged pull requests across three repositories</summary>
<br>

| Area | Pull request | Repository |
| --- | --- | --- |
| Tracing | [Add OpenTelemetry tracing to the coordinator](https://github.com/llm-d/llm-d-router/pull/2975) (Go) | `llm-d-router` |
| Nightly CI | [Reusable nightly e2e workflow for the AMD ROCm cluster](https://github.com/llm-d/llm-d-infra/pull/243) | `llm-d-infra` |
| Autoscaling CI | [AMD ROCm support for the Workload Variant Autoscaler nightly](https://github.com/llm-d/llm-d/pull/2467) | `llm-d` |
| Autoscaling CI | [AMD ROCm WVA nightly workflows](https://github.com/llm-d/llm-d/pull/2469) | `llm-d` |
| Autoscaling CI | [AMD ROCm deploy script for the KEDA + EPP nightly](https://github.com/llm-d/llm-d/pull/2583) | `llm-d` |
| Model serving | [Persistent model cache component for AMD vLLM](https://github.com/llm-d/llm-d/pull/2153) | `llm-d` |
| Autoscaling | [Match llm-d.ai/model-id to the served model name](https://github.com/llm-d/llm-d/pull/2310) | `llm-d` |
| Monitoring | [Cover prometheus-operated in the Prometheus serving certificate](https://github.com/llm-d/llm-d/pull/2309) | `llm-d` |

Plus three follow-up fixes and docs for the KEDA + EPP nightly: [#2659](https://github.com/llm-d/llm-d/pull/2659), [#2667](https://github.com/llm-d/llm-d/pull/2667), [#2707](https://github.com/llm-d/llm-d/pull/2707).

</details>

<details>
<summary><b>Other upstream work</b>: External Secrets Operator, OpenTelemetry Collector, Open Model Initiative, and more</summary>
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

## <img src="assets/icon-writing.svg" width="22" height="22" align="absmiddle" alt=""> Writing

- [Seeing Through the Stack: End-to-End and Fine-Grained Tracing in llm-d](https://llm-d.ai/blog/end-to-end-and-fine-grained-tracing-in-llm-d) (llm-d blog, August 2026, co-author)
- [MoRI in llm-d: P/D Disaggregation and Expert Parallelism for Long Context with GLM-5.3 on MI355X](https://llm-d.ai/blog/serving-long-context-workloads-with-llm-d-and-mori) (llm-d blog, November 2026, co-author)

<details>
<summary><strong>CNCF whitepaper initiatives and earlier writing</strong></summary>
<br>

I contribute to ongoing community work on:

- **[Foundations & Framework for Sustainable AI in Cloud-Native Environments](https://github.com/cncf/toc/issues/1675)**
- **Scheduling for Cloud Native AI**
- **Secrets Management in GitOps**

Earlier tutorials cover **External Secrets Operator, Vault, Argo CD, KEDA, buildpacks, and vClusters**. Browse [my LinkedIn articles and activity](https://www.linkedin.com/in/prateek1709/recent-activity/articles/).

</details>

## <img src="assets/icon-projects.svg" width="22" height="22" align="absmiddle" alt=""> Side projects

- [cloak](https://github.com/PrateekKumar1709/cloak): a local PII firewall for cloud models, powered by Lemonade (Go)
- [policyguard](https://github.com/PrateekKumar1709/policyguard): a security and governance MCP server for AI agent deployments (Python)

## <img src="assets/icon-toolkit.svg" width="22" height="22" align="absmiddle" alt=""> Technical toolkit

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/toolkit-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/toolkit-dark.svg">
    <img src="assets/toolkit-light.svg" width="100%" alt="Inference and serving: llm-d, vLLM, KServe, ROCm, MoRI, RDMA. GPU platforms and delivery: Kubernetes, Dragonfly, KEDA, Kueue, Argo CD, Terraform, Helm. Signals, data, and cloud: OpenTelemetry, Prometheus, Grafana, Kafka, OpenSearch, AWS. Code: Go, Python, Java.">
  </picture>
</p>

## <img src="assets/icon-next.svg" width="22" height="22" align="absmiddle" alt=""> What I'm exploring next

- **GPU scheduling:** topology-aware placement, gang scheduling, and admission control with Kueue.
- **Inference elasticity:** workload-aware autoscaling, queueing, and capacity tradeoffs with KEDA and KServe.
- **Distributed serving:** KV-cache placement, prefill/decode separation, and the interaction between routing and RDMA transport.

## <img src="assets/icon-connect.svg" width="22" height="22" align="absmiddle" alt=""> Let's compare notes

Interested in **distributed inference, GPU platforms, model delivery, or cloud-native AI**? Find me on [LinkedIn](https://www.linkedin.com/in/prateek1709/) or in [upstream discussions](https://github.com/search?q=author%3APrateekKumar1709+is%3Aissue&type=issues).

[Medium](https://medium.com/@prateek17) | [Website](https://prateekkumar1709.github.io/portfolio-website/) | [Newsletter](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7194460474376114178)

```
data: [DONE]
```
