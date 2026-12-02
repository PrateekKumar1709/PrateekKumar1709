<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/banner-dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="./assets/banner-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="Prateek Kumar — AI infrastructure engineer. Distributed inference connects request routing, prefill and decode GPUs, RDMA, Kubernetes autoscaling, and peer-to-peer model caching." width="1280">
</picture>

[About](#about) · [Projects](#projects) · [Open source](#open-source) · [Writing](#writing) · [Connect](#connect)

<a name="about"></a>

## <img src="./assets/icon-connect.svg" width="24" height="24" alt=""> A little about me

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/skills-carousel-dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="./assets/skills-carousel-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/skills-carousel-dark.svg">
  <img align="right" src="./assets/skills-carousel-light.svg" width="38%" alt="Skills carousel: distributed inference with llm-d, vLLM, KServe, ROCm, MoRI and RDMA; platforms with Kubernetes, Dragonfly, KEDA, Kueue, Argo CD and Terraform; systems tooling with Go, Python, OpenTelemetry, Prometheus, Grafana and Kafka. The full list is available below.">
</picture>

I'm **Prateek**, a **Staff Software Engineer at AMD**, based in New York. I work where **GPU systems, Kubernetes, and distributed inference** meet.

I'm drawn to what happens between layers: a cache that changes a routing decision, a network that limits a serving plan, or a scheduler that leaves usable GPUs out of reach. I like tracing those interactions until the system makes sense.

My background spans backend software, ML platforms, and GPU infrastructure. That gives me a broad view of a system, from the API and delivery workflow to the compute and signals underneath it.

### What I bring

- **Systems thinking.** I look at routing, caching, scheduling, and the fabric together. The interesting failures usually cross a boundary.
- **Hands-on ownership.** I enjoy turning an ambiguous problem into a design, writing the implementation, and staying involved once it is running.
- **A platform mindset.** I build shared capabilities that other teams can understand, adopt, and operate without depending on the original author.
- **Upstream collaboration.** I like working through designs with maintainers, fixing shared layers, and writing down what we learn.

I'm especially interested in **inference efficiency, KV-cache movement, GPU scheduling, and model delivery**. I'm continuing to go deeper into the interactions between those systems.

<details>
<summary><strong>Explore the full toolkit</strong></summary>

**Inference**

<p>
  <a href="https://llm-d.ai/"><img src="./assets/badge-llmd.svg" alt="llm-d" height="32"></a>
  <a href="https://docs.vllm.ai/"><img src="./assets/badge-vllm.svg" alt="vLLM" height="32"></a>
  <a href="https://kserve.github.io/website/"><img src="./assets/badge-kserve.svg" alt="KServe" height="32"></a>
  <a href="https://rocm.docs.amd.com/"><img src="./assets/badge-rocm.svg" alt="AMD ROCm" height="32"></a>
  <a href="https://github.com/ROCm/mori"><img src="./assets/badge-mori.svg" alt="MoRI" height="32"></a>
  <a href="https://github.com/ROCm/mori"><img src="./assets/badge-rdma.svg" alt="RDMA" height="32"></a>
</p>

**GPU platforms**

<p>
  <a href="https://kubernetes.io/"><img src="./assets/badge-kubernetes.svg" alt="Kubernetes" height="32"></a>
  <a href="https://d7y.io/"><img src="./assets/badge-dragonfly.svg" alt="Dragonfly" height="32"></a>
  <a href="https://keda.sh/"><img src="./assets/badge-keda.svg" alt="KEDA" height="32"></a>
  <a href="https://kueue.sigs.k8s.io/"><img src="./assets/badge-kueue.svg" alt="Kueue" height="32"></a>
  <a href="https://argo-cd.readthedocs.io/"><img src="./assets/badge-argocd.svg" alt="Argo CD" height="32"></a>
  <a href="https://developer.hashicorp.com/terraform"><img src="./assets/badge-terraform.svg" alt="Terraform" height="32"></a>
  <a href="https://helm.sh/"><img src="./assets/badge-helm.svg" alt="Helm" height="32"></a>
</p>

**Signals and data**

<p>
  <a href="https://opentelemetry.io/"><img src="./assets/badge-otel.svg" alt="OpenTelemetry" height="32"></a>
  <a href="https://prometheus.io/"><img src="./assets/badge-prometheus.svg" alt="Prometheus" height="32"></a>
  <a href="https://grafana.com/"><img src="./assets/badge-grafana.svg" alt="Grafana" height="32"></a>
  <a href="https://kafka.apache.org/"><img src="./assets/badge-kafka.svg" alt="Kafka" height="32"></a>
  <a href="https://opensearch.org/"><img src="./assets/badge-opensearch.svg" alt="OpenSearch" height="32"></a>
</p>

**Code and cloud**

<p>
  <a href="https://go.dev/"><img src="./assets/badge-go.svg" alt="Go" height="32"></a>
  <a href="https://www.python.org/"><img src="./assets/badge-python.svg" alt="Python" height="32"></a>
  <a href="https://dev.java/"><img src="./assets/badge-java.svg" alt="Java" height="32"></a>
  <a href="https://aws.amazon.com/"><img src="./assets/badge-aws.svg" alt="AWS" height="32"></a>
</p>

</details>

<a name="projects"></a>

## <img src="./assets/icon-projects.svg" width="24" height="24" alt=""> Things I'm building

### <img src="./assets/icon-fleet.svg" width="24" height="24" alt=""> [Cloak](https://github.com/PrateekKumar1709/cloak)

**Useful cloud AI without handing over every piece of context.** A Go privacy gateway built for the AMD Lemonade Developer Challenge. Cloak detects and pseudonymizes sensitive context locally, restores it in streaming responses, and can keep sensitive OpenAI-compatible requests on the device through Lemonade.

### <img src="./assets/icon-upstream.svg" width="24" height="24" alt=""> [PolicyGuard](https://github.com/PrateekKumar1709/policyguard)

**Make an agent's permissions and decisions inspectable.** An MCP project exploring policy validation, trust levels, audit history, and incident tracking, with Kubernetes packaging and a working kagent integration.

<a name="open-source"></a>

## <img src="./assets/icon-upstream.svg" width="24" height="24" alt=""> Built in the open

**llm-d** is where much of my inference work meets the community. I contribute across **AMD enablement, model caching, autoscaling validation, and request tracing**. I enjoy the work of making an integration easier for the next person to run, debug, and maintain.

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

## <img src="./assets/icon-writing.svg" width="24" height="24" alt=""> Notes from the stack

I write to make complicated systems easier to reason about. Recent co-authored pieces:

- **[Long-context serving with llm-d and MoRI](https://llm-d.ai/blog/serving-long-context-workloads-with-llm-d-and-mori)** — prefill/decode disaggregation, RDMA KV-cache transfer, and expert parallelism on AMD GPUs.
- **[Seeing Through the Stack](https://llm-d.ai/blog/end-to-end-and-fine-grained-tracing-in-llm-d)** — following a request through a distributed inference system with end-to-end and fine-grained tracing.

I also contribute to ongoing **CNCF whitepaper initiatives** on **[sustainable AI](https://github.com/cncf/toc/issues/1675)**, **cloud-native AI scheduling**, and **secrets management in GitOps**.

<details>
<summary><strong>Earlier writing and tutorials</strong></summary>

External Secrets Operator, Vault, Argo CD, KEDA, buildpacks, and vClusters. Browse [my LinkedIn articles](https://www.linkedin.com/in/prateek1709/recent-activity/articles/) or [Medium](https://medium.com/@prateek17).

</details>

<a name="connect"></a>

## <img src="./assets/icon-connect.svg" width="24" height="24" alt=""> Let's compare notes

If you're thinking about **distributed inference, GPU platforms, model delivery, or cloud-native AI**, I'd enjoy comparing notes.

<p>
  <a href="https://www.linkedin.com/in/prateek1709/"><img src="./assets/badge-linkedin.svg" alt="Connect on LinkedIn" height="34"></a>
  <a href="https://github.com/search?q=author%3APrateekKumar1709+is%3Apr&type=pullrequests"><img src="./assets/badge-contributions.svg" alt="Browse my upstream contributions" height="34"></a>
  <a href="https://medium.com/@prateek17"><img src="./assets/badge-medium.svg" alt="Read on Medium" height="34"></a>
  <a href="https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7194460474376114178"><img src="./assets/badge-newsletter.svg" alt="Visit my LinkedIn newsletter" height="34"></a>
</p>

[Personal site](https://prateekkumar1709.github.io/portfolio-website/)
