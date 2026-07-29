# Energy and hardware

Efficiency is not a final tuning step. It begins with selecting appropriate compute, storage, and network capabilities, then measuring actual demand and operating the workload to avoid unnecessary resource consumption.

```mermaid
flowchart TB
  W[Workload characteristics] --> S[Select compute, storage, and network]
  S --> R[Right-size requests and limits]
  R --> M[Measure utilization, cost, and emissions]
  M --> O[Optimize schedules and lifecycle]
  O --> W
```

## Design decisions

| Area | Questions to ask |
| --- | --- |
| Compute | Does the workload need general-purpose, memory-optimized, compute-optimized, GPU, or confidential compute capability? |
| Storage | What latency, throughput, durability, replication, and data-retention requirements justify the selected tier? |
| Networking | Can locality, caching, traffic shaping, or a simpler topology reduce avoidable transfer and processing? |
| Scheduling | Can development, batch, or non-critical work pause or shift to lower-demand windows? |

## Practical operating loop

1. Establish a utilization and cost baseline before making changes.
2. Set bounded autoscaling policies; a scale-out mechanism without limits can simply turn a capacity concern into a cost incident.
3. Right-size after observing real usage, and revisit the decision when workload behavior changes.
4. Use lifecycle policies and planned shutdown windows where the business requirements allow them.
5. Include reliability, security, and data-residency requirements in every efficiency decision.

!!! warning
    Do not infer energy efficiency from a VM family name or an isolated benchmark. Evaluate workload behavior and use current provider sustainability information for the intended region and service.

## Explore further

- Read the source [Energy Hardware Optimization module](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/0-Energy_Hardware_Optimization.md).
- Use the [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/) to evaluate architecture trade-offs.
- Review [Azure sustainability guidance](https://learn.microsoft.com/azure/architecture/framework/sustainability/sustainability-get-started).