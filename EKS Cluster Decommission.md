# EKS Cluster Decommissioning

## Purpose

Decommission unused per-account EKS infrastructure safely and repeatably, with minimal manual effort, for an expected frequency of 1 to 2 times per month. Deliver a decommissioning approach that is safe, low-touch, and auditable, with humans focused on approvals and policy decisions, while CI/CD and Terraform handle the repetitive execution.

### Scope

Included:

- EKS and Kubernetes-layer teardown
- Karpenter resources and related dependencies
- Terraform provider behavior during cluster teardown
- CI/CD automation for decommission flow

Excluded for now:

- Final deletion of retained business data in RDS and S3 (policy-driven follow-up)

### Current State

Each account provisions one EKS cluster with:

- Fargate for system workloads
- Karpenter controller, CRDs, NodePools, and EC2NodeClasses
- Kubernetes resources managed through kubernetes, helm, and kubectl providers
- Per-account configuration via var-files

Current `account_state` logic partially decommissions resources, but full teardown is incomplete and fragile. This is the highest priority issue to fix right now because if `terraform destroy` or `terraform apply` is run with `account_state = "decommissioned"` and the cluster no longer exists, **all resources using the kubernetes, helm, or kubectl providers will fail** because the providers cannot connect to a non-existent API endpoint.

**Technical questions:**

1. Is there a formal list of accounts by state (commissioned / to decommission)? Or is `account_state` in the tfvars the source of truth?
2. What happens to partner data in S3 and RDS after decommissioning — is there a data retention obligation or GDPR deletion requirement?
3. Are there any cross-account Route53 records or TLS certificates that need to be cleaned up as part of decommissioning?
4. Does the decommissioning workflow need an approval gate (e.g., a manager must approve the PR before apply)?
5. Do you want decommission runs as a dedicated manual workflow_dispatch job, or as normal merge apply when `account_state` flips?

### Open Stakeholder Decisions

1. Is account_state in var-files the source of truth for lifecycle status?
2. What is the required retention period for RDS and S3 data?
3. Who approves irreversible decommission actions in production?

### Governance and Data Retention

RDS and S3 handling remains a stakeholder decision.
Assumption for now:

- Some data must be retained for a defined period.
- Final deletion is a separate approved workflow after retention expiry.

### Key Gaps

1. Provider auth is unconditional, so plans/applies `aws get token` can fail when cluster endpoint no longer exists. This is the highest priority gap to fix.
2. EKS cluster is not fully lifecycle-controlled by decommission state.
3. Some Kubernetes-managed resources are still always managed e.g `aws_logging_configmap`
4. Destroy ordering is not fully enforced for all Kubernetes and Helm dependencies.
5. CI/CD matrices are hardcoded and require manual updates.

### Target Decommission Model

Use a two-step state transition:

1. pre-decommissioned:
   remove in-cluster resources while API is still reachable with `kubectl drain`
2. decommissioned:
   remove EKS infrastructure and remaining dependencies.

This avoids webhook/finalizer deadlocks and reduces failed destroy attempts.

### Required Terraform Changes

1. Refactor provider configuration so decommission states do not attempt live token auth against deleted clusters.
2. Add decommission gating for all Kubernetes-bound resources:
   - aws-auth module
   - logging namespace and logging configmap
   - EC2NodeClass manifests
3. Fix stale dependency reference to load balancer controller in Karpenter wiring (remove or implement resource).
4. Ensure GuardDuty EKS addon and other EKS-tied resources are state-aware.
5. Add cluster lifecycle handling so decommissioned accounts can fully remove EKS resources and safely handle absent outputs.

### Kubernetes Provider Strategy

Terraform providers cannot be conditionally declared, so use this pattern:

1. Make Kubernetes resources non-managed in decommission states via `count` or `for_each` logic.
2. Keep provider blocks syntactically valid with decommission-safe "dummy" configuration OR use `ignore_errors` / `prevent_destroy = false` approach (not recommended for production workflows)
3. Avoid exec token calls when the cluster is expected to be absent.

Outcome:

- Plan and apply remain stable after cluster teardown.
- No repeated failures from kubernetes, helm, or kubectl providers.

### Destroy Order respecting webhooks

Assumptions:
There is an IAM role available to GitHub Actions runners that has sufficient permissions to call `eks:DescribeCluster` and run `kubectl`.
Each account has one Terraform workspace / state file (evidenced by per-account `.tfvars` and separate `.tfbackend` configs implied by the code).

The correct destruction sequence, enforced via `depends_on` and `count`/conditional logic:

```text
Karpenter NodePools & NodeClasses 
    |
Karpenter Helm release 
    |
Karpenter CRD Helm release <- CRDs must go after Karpenter so finalisers are processed, then CRDs removed cleanly
    |
AWS Load Balancer Controller Helm release 
    |
Argo / Metaflow Helm releases 
    |
EKS Fargate profiles (already empty)
    |
EKS cluster addons (already empty)
    |
EKS cluster (module.eks) — destroyed last among k8s resources
    |
IAM roles, OIDC, SQS, CloudWatch log groups, VPC
```

The current code already handles Karpenter and NodeClasses. The missing piece is gating the remaining Helm releases and ultimately the EKS module itself.

### CI/CD Changes

Assumptions:
Human still approves distructive stages in protected environments.

1. Add dedicated decommission workflow using manual trigger with explicit confirmation
2. Generate account matrix dynamically from var-files and account_state.
3. Keep normal apply flow for commissioned accounts only.
4. Route decommissioned account operations through dedicated workflow stages removing the manual pre decommision steps above.
   - Stage A: pre-decommissioned apply
   - Stage B: decommissioned teardown apply

### Strengths and Weaknesses of the Proposed Approach

| Aspect | Strengths | Weaknesses |
| -------- | ----------- | ------------ |
| `account_state` state machine | Clean, declarative; existing pattern extended naturally | Requires two applies for full teardown; `terraform destroy -target` breaks state purity principle |
| decommission workflow | Human-controlled with confirmation gate; auditable | Manual trigger still required; not zero-touch |
| Dummy Kubernetes provider config | Prevents provider errors post-cluster deletion | Slightly unusual pattern; must be documented clearly |
| Ordered destroy sequence | Prevents webhook deadlocks | Relies on `depends_on` being respected; complex to test |

### What I would have added if I had more time

1. Code examples for CI/CD changes
2. Operational runbook
3. Success Criteria
