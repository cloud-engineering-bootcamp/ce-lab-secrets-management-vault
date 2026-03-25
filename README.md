# AWS Compliance Lab

This lab covers compliance framework selection, CIS control mapping, and gap analysis remediation for AWS environments.

## Contents

| File | Description |
|---|---|
| [framework-recommendations.md](framework-recommendations.md) | Framework selection for 3 company scenarios (HealthTech, B2B SaaS, Fintech) |
| [cis-control-mapping.md](cis-control-mapping.md) | CIS AWS Foundations Benchmark control mapping for a 2-tier AWS architecture |
| [gap-analysis.md](gap-analysis.md) | Compliance gap analysis and remediation roadmap based on a Security Hub CIS scan |

## Lab Overview

### Part 1 — Framework Recommendations
Analyzed 3 startup scenarios and recommended appropriate compliance frameworks based on industry, customer type, geography, and maturity stage:
- **Medisync** (HealthTech): HIPAA + SOC 2 + HITRUST CSF
- **Flowdock** (B2B SaaS, EU expansion): SOC 2 + ISO 27001 + GDPR
- **Spendwise** (Fintech, early-stage): CIS Benchmarks + NIST CSF + SOC 2 Type I + PCI DSS

### Part 2 — CIS Control Mapping
Mapped 11 CIS AWS Foundations Benchmark controls to a 2-tier architecture (ALB → EC2 → RDS) with supporting IAM, S3, and CloudTrail services. Each control includes current compliance status and specific remediation commands.

### Part 3 — Gap Analysis
Analyzed a fictional Security Hub scan result (score: 52/100, 7 failures) and produced a prioritized remediation roadmap. Fixing the 3 critical controls projects the score to approximately 77/100; fixing all 7 failures achieves 100/100 on the scanned control set.

## Architecture

```
Internet
    │
    ▼
ALB (public subnet)
    │
    ▼
EC2 - Node.js API (private subnet)
    │
    ▼
RDS PostgreSQL (private subnet)

Supporting: IAM · S3 (logs) · CloudTrail
```
