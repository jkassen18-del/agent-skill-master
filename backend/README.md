# Backend

APIs, databases, architecture, infrastructure and running services.

| Skill | What it does |
|---|---|
| [plan-architecture](skills/plan-architecture/SKILL.md) | Design or evaluate software architecture (requirements and scale numbers, options with trade-offs, boundaries, data ownership, sync vs async, consistency, failure modes, migration, ADRs, phased plan). |
| [build-backend](skills/build-backend/SKILL.md) | Implement backend APIs and services to production standard (status codes, RFC 9457 errors, pagination, versioning, idempotency keys, validation, authz, transactions, timeouts and retries, background jobs, tests). |
| [build-database](skills/build-database/SKILL.md) | Design schemas and make production-safe database changes (constraints, indexes, EXPLAIN, N+1, expand/contract migrations, online index builds, batched backfills, isolation, pooling, backups) with approval gates for destructive SQL. |
| [build-containers](skills/build-containers/SKILL.md) | Build and review container images and Kubernetes workloads (pinned non-root images, scanning, resources, probes, securityContext, PDB/HPA, graceful shutdown, Helm/Kustomize, rollout/rollback) and debug pods. |
| [build-iac](skills/build-iac/SKILL.md) | Write, review and apply IaC (Terraform/OpenTofu, Bicep, Pulumi, CloudFormation/CDK) with saved plans, locked remote state, pinned versions, policy checks, safe state surgery and drift control. |
| [operate-observability](skills/operate-observability/SKILL.md) | Design logs, metrics, OpenTelemetry traces, dashboards, SLOs with multiwindow burn-rate alerts, and telemetry cost control. |
| [operate-incident](skills/operate-incident/SKILL.md) | Run a production incident through triage, mitigation (rollback, flag off, scale, failover), comms, handover and a blameless postmortem; write runbooks. |
