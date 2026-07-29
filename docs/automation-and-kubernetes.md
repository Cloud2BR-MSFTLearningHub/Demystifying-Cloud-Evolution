# Automation and Kubernetes

Automation executes repeatable tasks. Orchestration coordinates those tasks, their dependencies, and their desired state. Kubernetes is a common orchestration platform because its controllers continuously reconcile declared workload state with observed cluster state.

```mermaid
flowchart LR
  G[Git repository] --> P[CI validation]
  P --> I[Infrastructure as code]
  I --> K[Kubernetes or cloud control plane]
  K --> C[Controllers reconcile desired state]
  C --> T[Telemetry and policy signals]
  T --> G
```

## Control-plane concepts

| Component | Responsibility |
| --- | --- |
| API server | Receives and validates desired-state requests. |
| Scheduler | Selects nodes for eligible workload pods. |
| Controllers | Detect differences between desired and observed state, then take corrective action. |
| Kubelet | Ensures assigned pods run on a node. |
| IaC pipeline | Creates and changes cloud resources through reviewed, versioned definitions. |

## A safe automation path

1. Store infrastructure and workload definitions in version control.
2. Validate syntax, policy, security posture, and change impact before deployment.
3. Use scoped identities and separate environments for testing and production.
4. Deploy progressively, observe results, and retain a tested rollback or recovery path.
5. Keep resource requests, limits, autoscaling bounds, and quotas aligned with the application's actual behavior.

!!! tip
    Kubernetes autoscaling is a control mechanism, not a capacity guarantee. Cluster quotas, node availability, service limits, and workload constraints can still prevent a scale-out operation.

## Explore further

- Read the source [Automation and Orchestration module](https://github.com/Cloud2BR-MSFTLearningHub/Demystifying-Cloud-Evolution/blob/main/1-Cloud_k8s_Scaling.md).
- Consult the current [Kubernetes documentation](https://kubernetes.io/docs/home/) and [Azure Kubernetes Service documentation](https://learn.microsoft.com/azure/aks/).