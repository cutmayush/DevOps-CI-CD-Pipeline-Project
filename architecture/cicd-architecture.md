# NovaPay CI/CD Architecture

## 1. Purpose

This document defines the CI/CD architecture used to deliver NovaPay Digital Bank services securely, compliantly, and without planned production downtime.

The pipeline automates source validation, build, testing, security, compliance, deployment, verification, and recovery. A release may progress only when all required gates succeed.

## 2. CI/CD Pipeline Flow

```mermaid
flowchart LR
    Developer[Developer] --> Git[Git Repository]
    Git --> PR[Pull Request and Review]
    PR --> CI[CI/CD Orchestrator]

    CI --> Build[Build and Package]
    Build --> Artifact[(Artifact Repository)]
    Artifact --> SAST[SAST]
    SAST --> Scan[Dependency and Container Scan]
    Scan --> Test[Integration and Contract Tests]
    Test --> DAST[DAST]
    DAST --> Policy[Policy and Compliance Gate]
    Policy --> Approve[Required Approval]
    Approve --> Deploy[Deployment Controller]

    Deploy --> BG[Blue-Green or Canary]
    BG --> Verify[Health and Metric Verification]
    Verify -->|Pass| Traffic[Shift Production Traffic]
    Verify -->|Fail| Rollback[Automatic Rollback]
    Traffic --> Monitor[Monitoring and Alerting]
    Monitor --> Complete[Release Complete]
```

The full pipeline source is stored in [CI/CD pipeline diagram](./diagrams/cicd-pipeline.mmd).

## 3. Pipeline Stages

| Stage | Required control | Failure behavior |
|---|---|---|
| Source control | Protected branches, pull request approval, signed or traceable commits | Block merge or release |
| Build | Reproducible versioned application and container artifact | Stop pipeline |
| SAST | Source-code vulnerability and secret detection | Stop on critical or policy-violating findings |
| Dependency scan | Open-source library vulnerability detection | Stop on critical or prohibited findings |
| Container scan | Vulnerability and configuration validation | Reject the image |
| Integration testing | Validate service interoperability and contracts | Stop pipeline |
| DAST | Test the deployed application in a non-production environment | Stop on critical or policy-violating findings |
| Policy and compliance | Validate RBI, PCI-DSS, approval, and segregation-of-duties policies | Block production promotion |
| Deployment approval | Require an authorized approver | Block production release |
| Deployment and verification | Check health, errors, latency, availability, and deployment behavior | Rollback or stop traffic shift |
| Monitoring | Observe application and infrastructure signals after release | Trigger alerting and rollback criteria |

## 4. CI/CD Components

### 4.1 Source Control

- Stores application and infrastructure code.
- Uses protected branches and required pull request reviews.
- Preserves commit, approval, and change history.
- Restricts direct pushes to production release branches.

### 4.2 CI/CD Orchestrator

- Coordinates pipeline stages and environment promotion.
- Uses short-lived pipeline identities.
- Prevents pipeline continuation after a mandatory gate fails.
- Records stage status, logs, artifacts, approvals, and evidence.

### 4.3 Build and Artifact Repository

- Builds once and promotes the same immutable artifact between environments.
- Tags artifacts with source commit and pipeline run identifiers.
- Stores container images in a controlled registry.
- Uses vulnerability-signed or otherwise approved release images.

### 4.4 Security and Compliance Gates

- Runs SAST, dependency scanning, container scanning, DAST, and policy evaluation.
- Uses a critical-vulnerability threshold defined in pipeline policy.
- Requires role separation between development, approval, security, compliance, and production deployment.
- Stores scan results and exceptions as auditable evidence.

### 4.5 Deployment Controller

- Deploys the approved artifact to Kubernetes or the selected application platform.
- Supports Blue-Green and Canary deployment strategies.
- Applies least-privilege deployment credentials.
- Coordinates traffic shifting and rollback.

### 4.6 Observability Platform

- Collects metrics, structured logs, traces, deployment events, and health checks.
- Uses an error budget and defined verification thresholds.
- Sends alerts for unhealthy deployments and service degradation.

## 5. Deployment Architecture

```mermaid
flowchart TB
    subgraph Kubernetes["Production Kubernetes Cluster"]
        LB[Ingress or Service Mesh]
        subgraph Blue["Blue Release"]
            BApp[Application]
            BDB[(Shared Database)]
        end
        subgraph Green["Green Release"]
            GApp[Application]
        end
        LB -->|Current traffic| BApp
        LB -.->|New release, no traffic or validation traffic| GApp
        BApp --> BDB
        GApp --> BDB
    end

    Deploy[Deployment Controller] --> Green
    Monitor[Prometheus, Logs, Traces, Alerts] --> Verify[Deployment Verification]
    LB --> Monitor
    Verify -->|Healthy| Shift[Shift Traffic]
    Verify -->|Unhealthy| Rollback[Restore Blue Traffic]
    Shift --> LB
```

The deployment source is stored in [deployment architecture diagram](./diagrams/deployment-architecture.mmd).

### 5.1 Blue-Green Deployment

1. Deploy and validate the new Green version while Blue remains live.
2. Run health checks and synthetic or smoke tests.
3. Shift production traffic to Green.
4. Keep Blue running during the verification period.
5. Retire Blue after verification succeeds.
6. Keep traffic on Blue and remove or retain Green for investigation if verification fails.

### 5.2 Canary Deployment

1. Deploy the new version beside the current version.
2. Route a small percentage of traffic to the Canary.
3. Compare error rate, latency, availability, and service-specific metrics with thresholds.
4. Increase traffic progressively: for example 5%, 25%, 50%, then 100%.
5. Pause or roll back immediately when a threshold is breached.
6. Promote the Canary only after the final verification period succeeds.

## 6. Database Release Architecture

Database changes use the Expand-Contract migration pattern so application and database versions can coexist.

```mermaid
flowchart LR
    Expand[Expand: Add Backward-Compatible Schema] --> Deploy[Deploy Compatible Application]
    Deploy --> Migrate[Migrate or Backfill Data]
    Migrate --> Verify[Validate Data and Application]
    Verify --> Switch[Switch Application to New Usage]
    Switch --> Contract[Contract: Remove Legacy Structures]
```

### Migration rules

- The old application version must continue to work during every migration phase.
- Additive schema changes are preferred before destructive changes.
- Data migrations must be resumable and idempotent.
- Backups or recovery points must exist before a destructive contract step.
- Migration and application rollback must preserve data integrity.
- Contract steps must wait until all old application versions are retired.

## 7. Security Architecture

- SAST, secret detection, dependency scanning, and container scanning run in CI.
- DAST runs against a controlled non-production environment.
- Critical findings stop the pipeline.
- Production deployment identities are separate from developer identities.
- Secrets are supplied from a dedicated secrets manager and are not stored in source code or pipeline logs.
- The pipeline, cluster, registry, database, and monitoring systems require least-privilege access.
- Security events and deployment actions are recorded in centralized audit logs.

## 8. Compliance and Evidence

Required evidence includes:

- Protected branch and pull request history
- Reviewer and approver records
- Commit and build identifiers
- Test, scan, and policy results
- Artifact registry and image provenance records
- Deployment start, traffic shift, verification, and rollback records
- Exception approvals and expiration dates

A pipeline execution must produce a traceable link from source commit to approved artifact and deployed release.

## 9. Reliability and Rollback

Deployment verification must include:

- Readiness and liveness checks
- Error rate
- Response latency
- Availability
- Service-specific health indicators
- Database and dependency health

Rollback is triggered when:

- Readiness checks fail
- Required health thresholds are exceeded
- Error or latency thresholds breach policy
- Canary validation fails
- Database compatibility or migration validation fails

For application rollback, traffic returns to the last healthy version while the failed release is stopped. Database changes must be backward-compatible and must not be reversed automatically unless integrity and application compatibility can be preserved.

## 10. Environment Strategy

| Environment | Purpose | Promotion control |
|---|---|---|
| Development | Fast feature build and unit validation | CI trigger and developer access |
| Test | Integration, contract, DAST, and security validation | Approved pipeline configuration |
| Staging | Production-like performance, migration, and release validation | Immutable approved artifact |
| Production | Live banking workloads | Separate identity, approval, policy, and audit controls |

## 11. Operational Targets

The architecture is designed to support:

- Commit-to-production time below two hours
- 99.999% availability
- Reduced MTTR below the current 4.5-hour baseline
- Automated rollback and traffic redirection
- End-to-end audit evidence

## 12. Traceability

| Requirement | Architecture support |
|---|---|
| Automated release pipeline | CI/CD orchestrator and immutable artifacts |
| Security gates | SAST, dependency, container, DAST, and policy stages |
| Compliance | Approval controls and centralized evidence |
| Blue-Green and Canary | Deployment controller and traffic management |
| Automated rollback | Health verification and rollback controller |
| Zero-downtime database migration | Expand-Contract migration pattern |
| Faster delivery and recovery | Automated promotion, verification, monitoring, and rollback |