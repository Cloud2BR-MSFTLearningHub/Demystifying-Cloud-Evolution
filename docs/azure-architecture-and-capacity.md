# Azure architecture and capacity

Azure services are delivered through connected physical and software layers. Workload teams interact with managed services and resource APIs, but resiliency still depends on underlying capacity, regional availability, quotas, and the architectural choices made before an incident.

```mermaid
flowchart TB
  P[Physical datacenters and hardware] --> N[Network and storage fabric]
  N --> V[Virtualization and resource management]
  V --> S[Platform and application services]
  S --> W[Customer workload]
  W --> M[Monitoring, policy, and operational feedback]
  M --> V
```

## Capacity-aware design

| Concern | Deliberate response |
| --- | --- |
| Subscription quotas | Monitor utilization, request increases before demand peaks, and include quota checks in deployment readiness. |
| SKU scarcity | Define compatible fallback SKUs and validate their application behavior ahead of time. |
| Zone constraints | Use zones where required, while avoiding unnecessary pinning that removes placement flexibility. |
| Regional availability | Plan secondary regions, data replication, and recovery objectives that meet business needs. |
| Scale events | Set autoscaling bounds, alert on allocation failures, and document escalation and fallback procedures. |

## Responding to a capacity signal

```mermaid
flowchart LR
  A[Deployment or scale request fails] --> B{Quota or physical capacity?}
  B -->|Quota| C[Validate scope and request or approve increase]
  B -->|Capacity| D[Try approved SKU, zone, or regional fallback]
  C --> E[Retry through controlled automation]
  D --> E
  E --> F[Record outcome and update runbook]
```

!!! warning
    A fallback only helps when it has been tested. Confirm service support, data-residency constraints, dependencies, performance, cost, and operational ownership before adding a region or SKU to an automated policy.

## Explore further

- Read the source [Azure architecture module](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/2-Azure_Stack_Architecture.md).
- Read the source [Azure capacity challenges module](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/3-Azure_Capacity_Challenges.md).
- Consult [Azure quotas](https://learn.microsoft.com/azure/quotas/quotas-overview), [Azure Service Health](https://learn.microsoft.com/azure/service-health/overview), and [Azure reliability guidance](https://learn.microsoft.com/azure/reliability/).