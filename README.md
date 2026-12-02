<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Prateek Kumar. I build the infrastructure under distributed LLM inference. Senior Member of Technical Staff, AMD AI Group. llm-d contributor. New York.">
  </picture>
</p>

I work on the platform layer that LLM inference runs on. At AMD's AI Group that means the Kubernetes platform behind a multi-cloud GPU fleet: GitOps delivery, observability, secrets management, and model and image caching. Upstream, I contribute to [llm-d](https://github.com/llm-d/llm-d), an open-source, Kubernetes-native stack for distributed LLM inference.

**The question I keep coming back to: when a request is slow, can you see exactly where the time went?** In the request captured for the llm-d tracing article, the entire EPP orchestration took 0.295 ms of 3,146 ms.

## Follow one request

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/trace-dark.svg">
    <img src="assets/trace-light.svg" width="100%" alt="A simplified trace waterfall of one inference request through llm-d. The root request span covers the whole request. EPP request_orchestration and the KV-cache index_lookup inside it are thin slivers: 0.295 ms of 3,146 ms in the published capture. The P/D proxy forward_request span contains prefill, with decode nested under it, and the vLLM engines emit llm_request spans. Bars are illustrative.">
  </picture>
</p>

## Selected work

<p align="center">
  <a href="https://llm-d.ai/blog/end-to-end-and-fine-grained-tracing-in-llm-d"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-tracing-dark.svg"><img src="assets/card-tracing-light.svg" width="32%" alt="Tracing the request path. Co-authored the llm-d tracing article and added OpenTelemetry tracing to the llm-d coordinator in Go."></picture></a>
  <a href="https://llm-d.ai/blog/serving-long-context-workloads-with-llm-d-and-mori"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-mori-dark.svg"><img src="assets/card-mori-light.svg" width="32%" alt="Long-context serving with MoRI. Co-authored the llm-d and MoRI study of P/D disaggregation and expert parallelism for long context on AMD MI355X GPUs."></picture></a>
  <a href="https://github.com/llm-d/llm-d-infra/pull/243"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-nightly-dark.svg"><img src="assets/card-nightly-light.svg" width="32%" alt="Nightly tests on AMD GPUs. Added the reusable nightly e2e workflow for the AMD ROCm cluster and the WVA and KEDA + EPP nightlies."></picture></a>
</p>

## Open source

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

</details>

<details>
<summary><b>Community</b>: OpenGitOps and CNCF whitepapers</summary>
<br>

- OpenGitOps (CNCF): member of the GitOps Patterns team and the content/security team
- CNCF whitepapers, contributing to:
  - [Cloud Native AI Sustainability: Foundations and Framework](https://github.com/cncf/toc/issues/1675) (CNCF TOC initiative, in progress)
  - Scheduling for Cloud Native AI
  - Secrets Management in GitOps

</details>

## Writing

<details open>
<summary><b>Inference</b></summary>
<br>

- [Seeing Through the Stack: End-to-End and Fine-Grained Tracing in llm-d](https://llm-d.ai/blog/end-to-end-and-fine-grained-tracing-in-llm-d) (llm-d blog, August 2026, co-author)
- [MoRI in llm-d: P/D Disaggregation and Expert Parallelism for Long Context with GLM-5.3 on MI355X](https://llm-d.ai/blog/serving-long-context-workloads-with-llm-d-and-mori) (llm-d blog, November 2026, co-author)

</details>

<details>
<summary><b>Kubernetes platform</b></summary>
<br>

- [Simplify Secret Management in Kubernetes Using ESO, Vault, and ArgoCD](https://www.linkedin.com/pulse/simplify-secret-management-kubernetes-using-eso-vault-prateek-kumar-zrare/)
- [Goodbye Dockerfiles, Hello Buildpacks](https://www.linkedin.com/pulse/goodbye-dockerfiles-hello-buildpacks-transform-your-container-kumar-lm15e/)
- [Scale Smarter: Mastering Event-Driven Scaling with KEDA on Kubernetes](https://www.linkedin.com/pulse/scale-smarter-mastering-event-driven-scaling-keda-kubernetes-kumar-ukf1e/)

</details>

## Side projects

- [cloak](https://github.com/PrateekKumar1709/cloak): a local PII firewall for cloud models, powered by Lemonade (Go)
- [policyguard](https://github.com/PrateekKumar1709/policyguard): a security and governance MCP server for AI agent deployments (Python)

## Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
    <img src="assets/stack-light.svg" width="100%" alt="Inference: llm-d, vLLM, KServe, KEDA, ROCm. Platform: Kubernetes, AWS, Terraform, Helm, Argo CD, GitHub Actions. Observability: OpenTelemetry, Prometheus, Grafana. Languages: Go, Python, Java, SQL, Shell.">
  </picture>
</p>

## Connect

[LinkedIn](https://www.linkedin.com/in/prateek1709/) | [Medium](https://medium.com/@prateek17) | [Website](https://prateekkumar1709.github.io/portfolio-website/) | [Newsletter](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7194460474376114178)

```
data: [DONE]
```
