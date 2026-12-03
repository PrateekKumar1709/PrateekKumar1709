<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/banner-dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="./assets/banner-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="Prateek Kumar — AI infrastructure engineer. Distributed inference connects request routing, prefill and decode GPUs, RDMA, Kubernetes autoscaling, and peer-to-peer model caching." width="1280">
</picture>

[About](#about) · [Toolkit](#toolkit) · [Projects](#projects) · [Open source](#open-source) · [Writing](#writing) · [Connect](#connect)

<a name="about"></a>

<h2><picture>  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/heading-about-dark-mobile.svg">  <source media="(max-width: 600px)" srcset="./assets/heading-about-light-mobile.svg">  <source media="(prefers-color-scheme: dark)" srcset="./assets/heading-about-dark.svg">  <img src="./assets/heading-about-light.svg" width="1280" alt="About"></picture></h2>

Staff Software Engineer at AMD, building GPU platforms and distributed inference systems. I bring hands-on systems depth, end-to-end ownership, and an upstream mindset.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/expertise-dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="./assets/expertise-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/expertise-dark.svg">
  <img src="./assets/expertise-light.svg" width="1280" alt="Expertise in serving systems, GPU platforms, reusable engineering, and upstream collaboration.">
</picture>

<a name="toolkit"></a>

<h2><picture>  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/heading-toolkit-dark-mobile.svg">  <source media="(max-width: 600px)" srcset="./assets/heading-toolkit-light-mobile.svg">  <source media="(prefers-color-scheme: dark)" srcset="./assets/heading-toolkit-dark.svg">  <img src="./assets/heading-toolkit-light.svg" width="1280" alt="Technical toolkit"></picture></h2>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/skills-carousel-dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="./assets/skills-carousel-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/skills-carousel-dark.svg">
  <img src="./assets/skills-carousel-light.svg" width="1280" alt="Auto-rotating skills carousel. Inference: llm-d, vLLM, KServe, ROCm, MoRI, RDMA. Platforms: Kubernetes, Dragonfly, KEDA, Kueue, Argo CD, Terraform. Systems: Go, Python, OpenTelemetry, Prometheus, Grafana, Kafka. A static full toolkit is available below.">
</picture>

<details>
<summary><strong>Explore the full toolkit</strong></summary>

**Inference:** llm-d, vLLM, KServe, AMD ROCm, MoRI, RDMA<br>
**GPU platforms:** Kubernetes, Dragonfly, KEDA, Kueue, Argo CD, Terraform, Helm<br>
**Signals and data:** OpenTelemetry, Prometheus, Grafana, Kafka, OpenSearch<br>
**Code and cloud:** Go, Python, Java, AWS

</details>

<a name="projects"></a>

<h2><picture>  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/heading-projects-dark-mobile.svg">  <source media="(max-width: 600px)" srcset="./assets/heading-projects-light-mobile.svg">  <source media="(prefers-color-scheme: dark)" srcset="./assets/heading-projects-dark.svg">  <img src="./assets/heading-projects-light.svg" width="1280" alt="Projects"></picture></h2>

### <img src="./assets/icon-fleet.svg" width="24" height="24" alt=""> [Cloak](https://github.com/PrateekKumar1709/cloak)

**A local privacy gateway for cloud AI.** Built in Go for the AMD Lemonade Developer Challenge. Detects and pseudonymizes sensitive context, restores it in streaming responses, and routes sensitive OpenAI-compatible requests to local Lemonade models.

### <img src="./assets/icon-upstream.svg" width="24" height="24" alt=""> [PolicyGuard](https://github.com/PrateekKumar1709/policyguard)

**Inspectable permissions for AI agents.** An MCP project for policy validation, trust levels, audit history, and incident tracking, packaged for Kubernetes with a working kagent integration.

<a name="open-source"></a>

<h2><picture>  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/heading-open-source-dark-mobile.svg">  <source media="(max-width: 600px)" srcset="./assets/heading-open-source-light-mobile.svg">  <source media="(prefers-color-scheme: dark)" srcset="./assets/heading-open-source-dark.svg">  <img src="./assets/heading-open-source-light.svg" width="1280" alt="Open source"></picture></h2>

I contribute to **llm-d** across AMD enablement, model caching, autoscaling validation, and request tracing. My focus is making the serving stack easier to run, debug, and maintain.

A few places to look:

- <img src="./assets/icon-inference.svg" width="20" height="20" alt=""> **[Following a request across the serving stack](https://github.com/llm-d/llm-d-router/pull/2975)** — OpenTelemetry context propagation and coordinator spans.
- <img src="./assets/icon-cache.svg" width="20" height="20" alt=""> **[Keeping models available between deployments](https://github.com/llm-d/llm-d/pull/2153)** — persistent model caching for AMD vLLM deployments.
- <img src="./assets/icon-gpu.svg" width="20" height="20" alt=""> **[Making autoscaling observable and testable](https://github.com/llm-d/llm-d/pull/2310)** — metrics correctness, alongside [ROCm nightly validation](https://github.com/llm-d/llm-d/pull/2583).

<details>
<summary><strong>Beyond inference: cloud-native contributions and community work</strong></summary>

More **llm-d** work includes [reusable AMD nightly orchestration](https://github.com/llm-d/llm-d-infra/pull/243), Workload Variant Autoscaler nightlies ([deployment](https://github.com/llm-d/llm-d/pull/2467), [workflows](https://github.com/llm-d/llm-d/pull/2469)), [Prometheus serving certificates](https://github.com/llm-d/llm-d/pull/2309), and KEDA/EPP follow-ups ([overlay paths](https://github.com/llm-d/llm-d/pull/2659), [CI fixes](https://github.com/llm-d/llm-d/pull/2667), [documentation](https://github.com/llm-d/llm-d/pull/2707)).

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector/pull/11223)** — tooling and generated-code checks.
- **[External Secrets Operator](https://github.com/external-secrets/external-secrets/pull/3774)** — Helm schema generation and [documentation tooling](https://github.com/external-secrets/external-secrets/pull/3806).
- **[Open Model Initiative](https://github.com/Open-Model-Initiative/OMI-Data-Pipeline/pull/30)** — API/database smoke tests, [DCO sign-off tooling](https://github.com/Open-Model-Initiative/OMI-Data-Pipeline/pull/197), [developer tooling](https://github.com/Open-Model-Initiative/OMI-Data-Pipeline/pull/27), and [CI checks](https://github.com/Open-Model-Initiative/OMI-Data-Pipeline/pull/28).
- **[OpenGitOps](https://github.com/open-gitops)** — community work on patterns and content/security.
- **[Kubespray](https://github.com/kubernetes-sigs/kubespray/pull/13120)** — proposed image-pull timeouts to prevent indefinite hangs.
- **[Actions Runner Controller](https://github.com/actions/actions-runner-controller/pull/4430)** — proposed additional listener metrics.
- **[OpenFeature](https://github.com/open-feature/playground/issues/253)** — proposed multi-architecture container builds, including ARM.
- **[CNCF Cloud Native AI](https://github.com/cncf/tag-runtime/issues/217)** — a proposal on cloud-native AI security.

[All pull requests](https://github.com/search?q=author%3APrateekKumar1709+is%3Apr&type=pullrequests) · [Merged work](https://github.com/search?q=author%3APrateekKumar1709+is%3Apr+is%3Amerged&type=pullrequests) · [Issues and proposals](https://github.com/search?q=author%3APrateekKumar1709+is%3Aissue&type=issues)

</details>

<a name="writing"></a>

<h2><picture>  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/heading-writing-dark-mobile.svg">  <source media="(max-width: 600px)" srcset="./assets/heading-writing-light-mobile.svg">  <source media="(prefers-color-scheme: dark)" srcset="./assets/heading-writing-dark.svg">  <img src="./assets/heading-writing-light.svg" width="1280" alt="Writing"></picture></h2>

I write to make complicated systems easier to reason about. Recent co-authored pieces:

- **[Long-context serving with llm-d and MoRI](https://llm-d.ai/blog/serving-long-context-workloads-with-llm-d-and-mori)** — prefill/decode disaggregation, RDMA KV-cache transfer, and expert parallelism on AMD GPUs.
- **[Seeing Through the Stack](https://llm-d.ai/blog/end-to-end-and-fine-grained-tracing-in-llm-d)** — following a request through a distributed inference system with end-to-end and fine-grained tracing.

I also contribute to ongoing **CNCF whitepaper initiatives** on **[sustainable AI](https://github.com/cncf/toc/issues/1675)**, **cloud-native AI scheduling**, and **secrets management in GitOps**.

<details>
<summary><strong>Earlier writing and tutorials</strong></summary>

External Secrets Operator, Vault, Argo CD, KEDA, buildpacks, and vClusters. Browse [my LinkedIn articles](https://www.linkedin.com/in/prateek1709/recent-activity/articles/) or [Medium](https://medium.com/@prateek17).

</details>

<a name="connect"></a>

<h2><picture>  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/heading-connect-dark-mobile.svg">  <source media="(max-width: 600px)" srcset="./assets/heading-connect-light-mobile.svg">  <source media="(prefers-color-scheme: dark)" srcset="./assets/heading-connect-dark.svg">  <img src="./assets/heading-connect-light.svg" width="1280" alt="Let’s connect"></picture></h2>

If you're thinking about **distributed inference, GPU platforms, model delivery, or cloud-native AI**, I'd enjoy comparing notes.

[LinkedIn](https://www.linkedin.com/in/prateek1709/) · [GitHub contributions](https://github.com/search?q=author%3APrateekKumar1709+is%3Apr&type=pullrequests) · [Medium](https://medium.com/@prateek17) · [Newsletter](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7194460474376114178)

[Personal site](https://prateekkumar1709.github.io/portfolio-website/)
