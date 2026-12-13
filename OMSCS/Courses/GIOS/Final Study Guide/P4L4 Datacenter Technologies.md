---
tags: OMSCS, GIOS, Datacenters, StudyGuide
---
# P4L4 Datacenter Technologies — Condensed

> **TL;DR:** Internet services are multi-tier (presentation, business logic, database) and scale out as **homogeneous** (any node does anything) or **heterogeneous** (specialized nodes) systems. Cloud computing works because of the **law of large numbers** and **economies of scale**. Know the deployment models, service models (IaaS/PaaS/SaaS), cloud requirements, and the failure-probability formula.
>
> Full notes: [P4L4 Datacenter Technologies](../P4L4%20Datacenter%20Technologies.md)

## Internet services
- Tiers: **presentation** (static content), **business logic** (dynamic content), **database**. They aren't necessarily separate processes or machines; **middleware** glues them together.
- Multi-process setups use IPC (RPC/RMI, shared memory…).
- Scale out with replicas, organized in one of three patterns: **boss-worker** (a front end distributes requests), **all equal**, or **specialized nodes**.

| | **Homogeneous** ("all equal") | **Heterogeneous** ("specialized") |
|---|---|---|
| Nodes | Any node can do any step (and can *reach* all data) | Nodes do specific steps or request types |
| Routing & management | Simple load balancer | Complex |
| Caching/locality | Hard to benefit | ✅ Good locality |
| Scaling | Add more nodes, processes or storage | Profile demand and scale the hot services; split or merge services |

## Cloud computing
**Origin story:** Amazon had capacity sitting idle outside the holiday peak and rented it out → **AWS/EC2**. **Animoto** (April 2008, Facebook launch) grew from **50 → 3,400 VMs in a week** (750k new users in 3 days), something impossible with in-house provisioning.

| Traditional | Ideal cloud |
|---|---|
| Provision for the expected **peak**; idle otherwise | **Elastic** capacity that tracks demand instantly, up and down |
| Demand > capacity → dropped requests, lost revenue | Cost proportional to demand; automatic; access anywhere; you don't own the hardware |

![Traditional vs. cloud capacity](../images/Pasted%20image%2020221205191247.png)

**What the cloud offers:** on-demand elastic resources, fine-grained usage-based pricing, professionally managed infrastructure, API-driven provisioning, shared and virtualized resources, and billing models (spot, reserved, marketplace).

**Why it works:**
- **Law of large numbers:** each customer's demand varies a lot, but the aggregate is steady.
- **Economies of scale:** bulk resources are cheaper per unit.

**Vision:** computing as a public **utility** (McCarthy, 1961). Limits: API lock-in, hardware dependence, latency, privacy/security. Know the **NIST definition**: on-demand network access to a shared pool of configurable resources, rapidly provisioned and released with minimal management effort.

## Deployment & service models
**Deployment:**
- **Public:** third-party tenants
- **Private:** in-house
- **Hybrid:** private plus public for failover, spikes or testing
- **Community:** shared by a group with a common mission

| Service model | You manage | Example |
|---|---|---|
| On-prem | Everything | A server in your closet |
| **IaaS** | OS, middleware, runtime, data, apps | AWS EC2 |
| **PaaS** | Data and apps | Google App Engine |
| **SaaS** | Just your data | Gmail |

![Service models](../images/Pasted%20image%2020221205193436.png)

## Cloud requirements
1. **Fungible** resources (identical, ephemeral)
2. **Elastic**, dynamic allocation
3. Management **at scale**
4. Dealing with **failures**
5. **Multi-tenancy:** performance and isolation
6. **Security:** protect customers from the provider, and the provider from customers

### Failure probability (quiz formula)
$$P(\text{some failure}) = 1 - (1-p)^n$$
With p = 0.03: **n = 10 → ~26%**, **n = 100 → ~95%**. At scale, failure is the normal case.

## Cloud-enabling technologies
- **Virtualization**
- **Resource provisioning/scheduling:** Mesos, YARN
- **Big data processing:** Hadoop MapReduce, Spark
- **Big data storage:** distributed append-only file systems, NoSQL, in-memory caches
- **Software-defined** networking, storage and datacenters
- **Monitoring:** Flume, CloudWatch, Log Insight, Datadog, Prometheus

The cloud as a big-data engine provides storage, processing, caching, query front ends, analytics/ML and streaming. Example stacks: **Hadoop** and **Berkeley BDAS** (Spark, Mesos, Tachyon…).

![Big data stacks](../images/Pasted%20image%2020221205195500.png)
