# Haythem Farjallah

**Software Engineer | Kubernetes & Cloud-Native Infrastructure | CKA**

Taichung, Taiwan · Open to DevOps, SRE, platform engineering and backend opportunities

I have two years of professional software engineering experience delivering backend changes to production through a five-environment release process, with peer review, QA gates and release demonstrations. My current engineering focus is Kubernetes instrumentation, reliability, resource management and cloud-native systems.

[Certified Kubernetes Administrator (CKA) — Linux Foundation, September 2026](https://www.credly.com/badges/f0e9c38b-3c89-48ad-b885-fb2ec7d42948/public_url) · [LinkedIn](https://www.linkedin.com/in/haythem-farjallah-a46737221) · [Email](mailto:haythem.farjallah4@gmail.com)

## Open-source engineering

I contribute to the Kubernetes ecosystem, with a focus on SIG Instrumentation, metrics correctness, performance testing and observability.

### Selected merged contributions

| Project | Contribution |
| --- | --- |
| Kubernetes SIGs / resource-state-metrics | [#145 — Unstructured resolver and store benchmarks](https://github.com/kubernetes-sigs/resource-state-metrics/pull/145) |
| Kubernetes / kube-state-metrics | [#3180 — CronJob parser parity tests](https://github.com/kubernetes/kube-state-metrics/pull/3180) |

### Selected ongoing contributions

The following changes are proposals under upstream review, not merged features.

| Project | Area |
| --- | --- |
| Kubernetes API server | [Watch-list duration metric tests (#144643)](https://github.com/kubernetes/kubernetes/pull/144643) · [Request duration behavioral tests (#144566)](https://github.com/kubernetes/kubernetes/pull/144566) |
| Metrics Server | [HTTP 431 errors with large group headers (#1934)](https://github.com/kubernetes-sigs/metrics-server/pull/1934) |
| Kubernetes Mixin | [NUMA allocation miss dashboard panels (#1349)](https://github.com/kubernetes-sigs/kubernetes-mixin/pull/1349) |
| Resource State Metrics | [Metric label sanitization (#173)](https://github.com/kubernetes-sigs/resource-state-metrics/pull/173) |
| OpenTelemetry Collector Contrib | [Stanza log error propagation (#53234)](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53234) |

[Browse my upstream pull requests](https://github.com/pulls?q=is%3Apr+author%3Ahaythem-farjallah)

## Selected engineering projects

| Repository | What it demonstrates |
| --- | --- |
| [kubewatch](https://github.com/haythem-farjallah/kubewatch) | Go CLI for streaming Kubernetes pod changes using the watch API, with namespace and label filtering. |
| [Kubepeek](https://github.com/haythem-farjallah/Kubepeek) | Go CLI for inspecting pod state directly through client-go. |
| [school-app](https://github.com/haythem-farjallah/school-app) | Spring Boot and React application; delivery automation and observability work. |
| [terraform-floci-portfolio](https://github.com/haythem-farjallah/terraform-floci-portfolio) | Infrastructure-as-code practice with local AWS-compatible emulation. Real AWS deployment is planned, not yet validated. |

## Reliability engineering lab

I maintain a two-node kubeadm lab with Cilium and Gateway API. I use randomized fault-injection scripts to practice diagnosing unknown failures under time pressure, including kubelet failures, certificate expiry, disk pressure and container-runtime configuration errors.

The lab also covers cluster upgrades, etcd backup and recovery, RBAC, Helm and Kustomize.

## Engineering interests

- Kubernetes internals, resource allocation, metrics and instrumentation
- Linux troubleshooting, networking, CI/CD and infrastructure automation
- AI inference infrastructure, workload diagnostics and performance investigation (current learning and research direction)

**Tools:** Go, Python, Java / Spring Boot, Node.js, Kubernetes, Docker, Linux, Bash, Cilium, Helm, Jenkins, Prometheus, Grafana, Git.

