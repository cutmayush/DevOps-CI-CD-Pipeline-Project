# NovaPay Digital Bank
## CI/CD Pipeline Requirements

## 1. Overview
NovaPay Digital Bank is a fictional RBI-licensed digital bank currently using manual SSH-based production deployment.

The objective is to replace that process with an automated, secure, and zero-downtime CI/CD architecture that supports:
- automated build and release management,
- security scanning,
- compliance enforcement,
- controlled deployment strategies,
- rollback and recovery,
- zero-downtime database migration.

### Key Targets
- Commit-to-production: < 2 hours
- Availability target: 99.999%
- Current MTTR baseline: 4.5 hours

---

## 2. Current State and Problems
### Current State
- Manual SSH-based production deployments
- Fortnightly release cycle
- No automated compliance verification
- 17 RBI audit non-conformances
- MTTR of 4.5 hours

### Main Problems
- Human dependency causes configuration and release errors
- Slow recovery and slow delivery cycle
- High deployment risk with no automated rollback
- Security and compliance checks are not integrated into release flow



## 3. Objectives
The solution must:
1. Automate the release pipeline
2. Enforce security controls before production rollout
3. Validate applications through testing and verification
4. Meet RBI, PCI-DSS v4.0, and Segregation of Duties requirements
5. Support blue-green and canary deployment
6. Enable zero-downtime database migration
7. Reduce deployment risk and improve availability



## 4. CI/CD Pipeline Flow

The CI/CD pipeline follows the following controlled release flow:

```
Source Control
      ↓
Build
      ↓
SAST
      ↓
Dependency & Container Scanning
      ↓
Integration & Contract Testing
      ↓
DAST
      ↓
Policy & Compliance Gate
      ↓
Approval
      ↓
Blue-Green / Canary Deployment
      ↓
Health Verification
      ↓
    ┌───────────────┐
    │               │
   Pass            Fail
    ↓               ↓
Shift Traffic   Automatic Rollback
    ↓               ↓
Monitor &      Restore Healthy
Release        Version
Complete
```

## 5. Required Pipeline Stages
| Stage                                  | Purpose                            | Mandatory                                                   
--------------------------------------------------------------------------------------------------------------------------------------------
Requirement 
| **1. Source Control**                  | Controlled code changes            | Versioning, branching, PR review, and protected production branch       |
| **2. Build**                           | Create deployable artifact         | Reproducible build with versioned output                                |
| **3. SAST**                            | Detect source-code vulnerabilities | Static security analysis with threshold checks                          |
| **4. Dependency & Container Scanning** | Detect known vulnerabilities       | Scan third-party libraries and container images                         |
| **5. Integration & Contract Testing**  | Validate interoperability          | Block release on failed integration or contract tests                   |
| **6. DAST**                            | Detect runtime security issues     | Run security tests against a non-production application                 |
| **7. Policy & Compliance Gate**        | Enforce governance                 | Validate RBI requirements, PCI-DSS, role separation, and approval rules |
| **8. Deployment & Verification**       | Release and verify health          | Deploy safely and verify health and metrics before full 


### Stage Rules
- Any critical failure must stop progression.
- No release may proceed without required approvals and checks.
- Deployment verification must include health, error, latency, and availability signals.


## 6. Zero-Downtime Requirements
### Deployment Availability
- Active production version must remain available during release.
- New version must be validated before full traffic shift.
- Traffic moves only after health checks pass.
- Failed deployment must not cause unnecessary outage.

### Deployment Principles
- Deploy → Validate → Shift Traffic → Monitor → Complete
- If validation fails: Deploy → Validate → Fail → Stop/Rollback


## 7. Deployment Strategies
### Blue-Green Deployment
- Blue = current live version
- Green = new version under preparation
- Deploy to inactive environment first
- Validate health before traffic switch
- If validation fails, keep traffic on Blue

### Canary Deployment
- Route a small percentage of traffic to the new version
- Gradually increase traffic after checks pass
- Stop rollout immediately if thresholds are breached

### Automated Rollback
If health or reliability checks fail:
- stop traffic migration,
- keep the last healthy version active,
- rollback or halt the release,
- record failure for investigation.


## 8. Database Migration Requirements
The database migration strategy must follow the Expand-Contract model to ensure zero downtime.

### Migration Flow
1. Expand schema in a backward-compatible way
2. Deploy compatible application version
3. Migrate data or application usage gradually
4. Validate results
5. Remove legacy dependencies
6. Contract database structures

### Requirements
- Existing application version must keep working during migration
- Old and new versions must coexist safely during transition
- Failures must preserve database integrity and allow recovery


## 9. Security Requirements
NovaPay must implement security as a pipeline gate.

### Required Security Controls
- SAST for source code scanning
- Dependency scanning for third-party libraries
- Container image scanning for vulnerabilities
- DAST for running application validation
- Security audit logs and traceability

### Security Gate Rule
A critical security issue must prevent release advancement toward production.


## 10. Compliance Requirements
The architecture must support:
- RBI compliance controls
- PCI-DSS v4.0 alignment
- Segregation of Duties
- controlled production access
- auditable release records
- exception handling with approval and documentation

### Required Evidence
- commit history
- PR approvals
- build and test results
- security findings
- deployment and rollback records
- release authorization records

## 11. Performance and Availability Targets
| Metric                |                    Target                 |
|-----------------------|-------------------------------------------|
| Commit-to-production  |                   < 2 hours               |
| Availability          |                    99.999%                |
| Recovery objective    |             lower MTTR than 4.5 hours     |

### Operational Metrics to Track
- pipeline execution time
- deployment success/failure rate
- rollback frequency
- error rate
- response latency
- application availability
- MTTR


## 12. Success Criteria
The project is successful when it delivers:
- end-to-end automated CI/CD with 8 required stages,
- zero-downtime release capability,
- blue-green and canary deployment support,
- automated rollback,
- zero-downtime database migration,
- security gates integrated into delivery,
- compliance evidence and auditability,
- release performance within the target time and availability goals.


## Final Success Statement
NovaPay will achieve a production-ready CI/CD architecture that delivers secure, compliant, zero-downtime releases with measurable reliability and operational improvement over the current manual deployment model.