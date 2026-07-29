# Cloud foundations

Cloud computing is the current expression of a longer arc: programmable machines made computation repeatable, virtualization made resources more flexible, and cloud platforms made infrastructure programmable at global scale. That history matters because physical constraints still shape present-day availability, performance, and cost.

```mermaid
timeline
  title Computing to cloud evolution
  1800s : Programmable mechanisms and algorithms
  1930s-1940s : Formal computation and electronic systems
  1950s-1990s : Mainframes, personal computing, and the internet
  1990s-2010s : Virtualization and public cloud platforms
  2010s-present : Cloud-native systems, accelerators, and AI workloads
```

## Concepts that persist

| Concept | Why it matters in cloud design |
| --- | --- |
| Instructions separate from hardware | Infrastructure and applications can be described, versioned, and deployed independently of a specific server. |
| Abstraction | Managed services hide implementation details, but workload teams still choose durability, latency, security, and cost trade-offs. |
| Shared resources | Multi-tenant platforms require quotas, isolation boundaries, and explicit governance. |
| Physical limits | CPUs, GPUs, networking, cooling, power, and datacenter footprint constrain what can be delivered in a region. |

## From cloud foundations to AI workloads

Modern AI workloads make the connection unusually visible. Specialized accelerators and high-throughput storage can increase demand for limited capacity, while reliable operations require the same fundamentals as any distributed system: availability planning, identity controls, monitoring, and failure recovery.

!!! note
    Historical dates and examples in the original module are illustrative learning material. Use primary sources when historical precision is important.

## Explore further

- Read the original [Cloud Evolution overview](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/README.md).
- Review the [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/) for current design guidance.
- Open the editable [cloud evolution timeline](cloud-evolution-timeline.drawio).