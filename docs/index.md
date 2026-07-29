# Demystifying Cloud Evolution

This community learning hub connects the history of computing to modern cloud design: hardware and energy constraints, automation and Kubernetes, Azure's layered architecture, and capacity-aware operations. It is designed for exploration and discussion, not as production deployment guidance.

!!! warning
    The examples and learning modules are community material. Validate security, compliance, service availability, quotas, cost, and support requirements against current Microsoft documentation before applying an approach to a real workload.

```mermaid
flowchart LR
  H[Computing foundations] --> I[Infrastructure and energy]
  I --> O[Automation and orchestration]
  O --> A[Azure architecture]
  A --> C[Capacity-aware operations]
  C --> R[Resilient cloud workloads]
```

<div class="guide-grid">
  <a class="guide-card" href="cloud-foundations/"><strong>Cloud foundations</strong>Trace the ideas that connect early computing, virtualization, cloud platforms, and current AI-era workloads.</a>
  <a class="guide-card" href="energy-and-hardware/"><strong>Energy and hardware</strong>Relate workload design, hardware choices, resource utilization, and operational efficiency.</a>
  <a class="guide-card" href="automation-and-kubernetes/"><strong>Automation and Kubernetes</strong>Understand declarative infrastructure, Kubernetes control loops, CI/CD, and policy-driven operations.</a>
  <a class="guide-card" href="azure-architecture-and-capacity/"><strong>Azure architecture and capacity</strong>Explore layered Azure services, quotas, SKU flexibility, and capacity response patterns.</a>
</div>

## Start here

| Learning goal | Start with |
| --- | --- |
| Build historical context for cloud concepts | [Cloud foundations](cloud-foundations.md) |
| Make efficiency a workload-design concern | [Energy and hardware](energy-and-hardware.md) |
| Learn the orchestration control loop | [Automation and Kubernetes](automation-and-kubernetes.md) |
| Design for Azure capacity constraints | [Azure architecture and capacity](azure-architecture-and-capacity.md) |

## How to use this hub

- Follow the pages in order for a connected story, or use the left navigation to focus on one topic.
- Treat the original learning modules as detailed reference material: [overview](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/README.md), [energy](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/0-Energy_Hardware_Optimization.md), [orchestration](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/1-Cloud_k8s_Scaling.md), [Azure layers](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/2-Azure_Stack_Architecture.md), and [capacity](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/3-Azure_Capacity_Challenges.md).
- The original [Draw.io timeline](cloud-evolution-timeline.drawio) remains available as an editable source artifact.

## Prerequisites

No Azure sign-in is needed to read this material. For hands-on work, use a non-production subscription, apply least privilege, and consult the linked Microsoft documentation for current service behavior.