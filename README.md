# Haythem Farjallah

**Software Engineer | Kubernetes contributor in SIG Instrumentation | CKA**

Taichung, Taiwan · Go · Kubernetes · Observability · Java / Spring Boot · Node.js

Four years of hands-on backend engineering, two of them full-time on production systems, shipping through a five-environment release process with peer review, QA gates and release demonstrations. Today my engineering work is upstream Kubernetes: instrumentation, metrics correctness, reliability and performance testing.

[Certified Kubernetes Administrator (CKA): Linux Foundation, 2026](https://www.credly.com/badges/f0e9c38b-3c89-48ad-b885-fb2ec7d42948/public_url) · [LinkedIn](https://www.linkedin.com/in/haythem-farjallah-a46737221) · [Email](mailto:haythem.farjallah4@gmail.com)

## Open-source engineering

I contribute to the Kubernetes ecosystem with a focus on [SIG Instrumentation](https://github.com/kubernetes/community/tree/master/sig-instrumentation): code, tests and reviews, done with the SIG's maintainers.

### Merged

| Project | Contribution |
| --- | --- |
| Kubernetes / kube-state-metrics | [#3180: CronJob parser parity tests against `robfig/cron`](https://github.com/kubernetes/kube-state-metrics/pull/3180) |
| Kubernetes SIGs / resource-state-metrics | [#145: Unstructured resolver and store benchmarks](https://github.com/kubernetes-sigs/resource-state-metrics/pull/145) |

### In review

| Project | Contribution |
| --- | --- |
| Kubernetes API server | [Watch-list duration metric tests (#144643)](https://github.com/kubernetes/kubernetes/pull/144643) · [Request duration behavioral tests (#144566)](https://github.com/kubernetes/kubernetes/pull/144566) |
| Metrics Server | [HTTP 431 errors with large group headers (#1934)](https://github.com/kubernetes-sigs/metrics-server/pull/1934) |
| Kubernetes Mixin | [NUMA allocation miss dashboard panels (#1349)](https://github.com/kubernetes-sigs/kubernetes-mixin/pull/1349) |
| Resource State Metrics | [Metric label sanitization (#173)](https://github.com/kubernetes-sigs/resource-state-metrics/pull/173) |
| Kubernetes Community | [Graduation guide for the metrics, custom-metrics and external-metrics APIs, KEP-5207 (#9182)](https://github.com/kubernetes/community/pull/9182) |
| OpenTelemetry Collector Contrib | [Stanza log error propagation (#53234)](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53234) |

### Reviews

- [kubernetes #144026](https://github.com/kubernetes/kubernetes/pull/144026): tracing review. The author confirmed and fixed three bugs I found.
- resource-state-metrics: reviews and regression tests on [#88](https://github.com/kubernetes-sigs/resource-state-metrics/pull/88), [#143](https://github.com/kubernetes-sigs/resource-state-metrics/pull/143) and [#155](https://github.com/kubernetes-sigs/resource-state-metrics/pull/155).

[Browse all my upstream pull requests](https://github.com/pulls?q=is%3Apr+author%3Ahaythem-farjallah)

## Selected engineering projects

| Repository | What it demonstrates |
| --- | --- |
| [Node Orchestra](https://github.com/haythem-farjallah/project_node_orchestra) | Node.js 24 backend for a choir and orchestra organization. CI with real database services, immutable container images, and two replicas on a Cilium-based Kubernetes cluster with Redis-backed Socket.IO and verified graceful pod replacement. |
| [kubewatch](https://github.com/haythem-farjallah/kubewatch) | Go CLI that streams Kubernetes pod changes through the watch API, with namespace and label filtering and graceful shutdown. |
| [Kubepeek](https://github.com/haythem-farjallah/Kubepeek) | Go CLI for inspecting pod state directly through client-go. |
| [terraform-floci-portfolio](https://github.com/haythem-farjallah/terraform-floci-portfolio) | Terraform infrastructure as code, run against a local AWS-compatible emulator. |
| [school-app](https://github.com/haythem-farjallah/school-app) | Spring Boot and React platform with Docker Compose, a Jenkins pipeline, SonarQube, and Prometheus, Grafana, Loki and Tempo for observability. |

## Reliability engineering lab

I maintain a two-node kubeadm lab with Cilium and Gateway API. Randomized fault-injection scripts let me practise diagnosing unknown failures under time pressure, including kubelet failures, certificate expiry, disk pressure and container-runtime configuration errors.

The lab also covers cluster upgrades, etcd backup and recovery, RBAC, Helm and Kustomize.

## Engineering interests

- Kubernetes internals, resource allocation, metrics and instrumentation
- Linux troubleshooting, networking, CI/CD and infrastructure automation
- AI inference infrastructure, workload diagnostics and performance investigation

**Tools:** Go, Python, Java / Spring Boot, Node.js, Kubernetes, Docker, Linux, Bash, Cilium, Helm, Terraform, OpenTelemetry, Prometheus, Grafana, Jenkins, GitHub Actions, Git.
