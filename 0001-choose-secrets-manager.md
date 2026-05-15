ADR 0001: Choose Secrets Manager for Multi-Cloud (Azure + AWS)

Status: Accepted
Date: 2026-05-15
Decision Driver: Need a single secrets solution for applications running on AKS and ECS, with GitOps pipelines on both Azure DevOps and GitHub Actions.

Context

We are building a multi-cloud application (Azure AKS + AWS ECS) that must:

· Store database credentials, API keys, and TLS certificates.
· Rotate secrets automatically without application restart.
· Support dynamic secrets (e.g., short-lived PostgreSQL tokens).
· Be auditable by security teams (who use both Azure and AWS native tools).
· Work with Terraform and Helm.

Two primary options:

1. Azure Key Vault (native Azure) + AWS Secrets Manager (native AWS) – dual native
2. HashiCorp Vault (self-managed or HCP Cloud) – single control plane

Decision

We will use HashiCorp Vault (HCP Cloud managed) as the single secrets backend across both clouds.

Rationale

1. Multi-cloud uniformity – One API, one authentication method (JWT/OIDC), one audit log. Avoids training two teams on two different secrets engines.
2. Dynamic secrets – Key Vault & AWS Secrets Manager support static secrets + rotation, but Vault can generate ephemeral, just-in-time database credentials (e.g., for PostgreSQL or RDS) – reducing long-lived secret risk.
3. GitOps compatibility – With Vault Agent Injector, Kubernetes pods (AKS) and ECS tasks can retrieve secrets without code changes. Also works with Terraform Cloud and GitHub Actions via vault-action.
4. Central audit – Security team can query a single SIEM (Splunk/Datadog) for all secret access, instead of merging Azure Monitor logs and CloudTrail.
5. Compliance – Our compliance (SOC2, ISO 27001) requires proof of secret rotation. Vault's rotation policies are declarative and easier to evidence.

Trade-offs / Consequences

Positive:

· Reduced cognitive load for developers.
· One disaster recovery procedure (Vault cluster in primary cloud + standby in secondary).
· Advanced features like secret leasing and revocation.

Negative:

· Additional cost – HCP Cloud starts at ~$0.10 per secret/month plus cluster fee. Dual native would be cheaper at low scale (Key Vault is ~$0.03 per 10k transactions).
· Operational overhead – Even with HCP managed, we must configure replication and backup policies. Dual native is "set and forget" per cloud.
· Latency – If all secrets are read from a Vault cluster in one cloud, the other cloud may see slight latency (few ms). Acceptable for non-performance-critical paths.

Alternatives Considered

Alternative Why Rejected
Azure Key Vault + AWS Secrets Manager independently Creates secret sprawl; two audit logs; rotation policies drift over time.
Azure Key Vault only, with cross-cloud replication (not supported) AWS workloads would have high latency and no native AWS IAM integration.
Sealed Secrets (Bitnami) + kubectl No dynamic secrets, no rotation, and only works on Kubernetes (not ECS).

Implementation Outline

· Provision HCP Vault cluster in Azure (closer to primary workload).
· Enable AWS Secrets Engine and Azure Key Vault Secrets Engine within Vault (so Vault acts as a proxy to native services when needed).
· For PostgreSQL and RDS, use Vault’s Database Secrets Engine for dynamic credentials.
· Integrate with AKS via Vault CSI Provider (secrets appear as volumes). Integrate with ECS via Vault Agent Sidecar.
· Terraform modules will call vault_provider to write policies and roles.

Validation

· Security team has signed off on the audit log consolidation.
· Load test: 1000 secrets reads/sec from AWS to Azure Vault → avg latency < 15ms – acceptable.
