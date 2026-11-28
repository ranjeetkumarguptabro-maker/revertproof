# Well-Architected Review: RevertProof (Sanitized Public Edition — BEFORE Remediation)

> **Sanitization Notice:** Account identifiers, specific RDS hostnames, S3 bucket suffixes, and secret ARNs have been redacted (`<AWS_ACCOUNT_ID>`, `<REDACTED_*>`) for public GitHub publication.

## Coverage Audit
- Run: `war-20261127-103100-rel` | Started: `2026-11-27T10:31:00Z` | Mode: `pillar-scoped (Reliability)`
- Review Integrity: no embedded instructions found
- Skill Source: Official `aws/agent-toolkit-for-aws` (`plugins/aws-core/skills/aws-well-architected-review/SKILL.md`, v4)
- Documentation Retrieval Disclosure: Initial assessment ran in disclosed title-based mode (`mcp_error: aws___read_documentation not available in this session`); canonical Reliability Pillar BP IDs (`REL02-BP01`, `REL05-BP03`, `REL06-BP01`, `REL06-BP03`) were subsequently verified directly against live `docs.aws.amazon.com/wellarchitected/latest/reliability-pillar`.
- Evidence sources inspected directly: `infra/cloudformation/revertproof-stack.yaml`, `buildspec.yml`, `src/revertproof/aws_integration.py`, `src/revertproof/db.py`, `src/revertproof/gate.py`, and live deployed AWS CloudFormation stack `revertproof-hackathon` (`eu-north-1`).

## Executive Summary
- **Date**: 2026-11-27
- **Workload**: RevertProof — Database-Aware Deployment Rollback Verification Platform
- **Business Criticality**: High (CI/CD deployment safety gate protecting production database rollbacks)
- **Pillar Scope**: Reliability (REL01–REL13)
- **Findings (Pre-Remediation)**: 1 Critical, 3 High, 2 Medium, 1 Low
- **Overall Pre-Remediation Maturity**: 3/5 — Strong foundational isolation, encryption, TLS, and fail-closed gating (`exit 1`/`exit 2`), but private VPC routing gaps, unrouted CloudWatch alarms, Single-AZ RDS, and non-adaptive AWS SDK retry settings created avoidable reliability risks.

## Key Pre-Remediation Findings (Reliability Pillar)

### REL-01 (Critical — `REL02-BP01`) — Private VPC Subnets Lacked S3 Gateway VPC Endpoint
- **Evidence**: `infra/cloudformation/revertproof-stack.yaml:70-89, 317-323`
- **Impact Assessment**: Impact Severe, Likelihood High (Critical) — `SafetyGateCodeBuild` attached to private subnets had no S3 Gateway Endpoint on `PrivateRouteTable`.
- **Recommendation**: Add a least-privilege S3 Gateway VPC Endpoint on `PrivateRouteTable`.

### REL-02 (High — `REL06-BP01`, `REL06-BP03`) — CloudWatch Alarm Had No SNS Notification Actions and Missed RDS Health
- **Evidence**: `infra/cloudformation/revertproof-stack.yaml:223-239`
- **Impact Assessment**: Impact Moderate, Likelihood High (High) — `DeploymentBlockedAlarm` had no `AlarmActions`, monitored only `Domain=banking`, and no RDS `FreeStorageSpace` or `CPUUtilization` alarms existed.
- **Recommendation**: Create a Customer-Managed KMS-encrypted Amazon SNS topic (`AlertsKmsKey` + `RevertProofAlertsTopic`) permitting `cloudwatch.amazonaws.com` encryption/publish (`aws:SourceAccount`), wire `AlarmActions` to `DeploymentBlockedAlarm` (`Domain=all`), and add RDS health alarms.

### REL-03 (High — `REL10-BP01`) — Single-AZ Amazon RDS PostgreSQL Instance
- **Evidence**: `infra/cloudformation/revertproof-stack.yaml:134-171`
- **Impact Assessment**: Impact Severe, Likelihood Medium (High) — Single-AZ RDS can temporarily interrupt CI gating during an AZ event. Planned for multi-team enterprise rollout.

### REL-04 (High — `REL05-BP03`) — Default `boto3` Clients Lacked Adaptive Retries & Explicit Timeouts
- **Evidence**: `src/revertproof/aws_integration.py:32, 57, 98`
- **Impact Assessment**: Impact Moderate, Likelihood High (High) — Transient AWS API throttling or socket stalls risked silent evidence loss or stalled CI builds.
- **Recommendation**: Apply shared `botocore.config.Config(retries={"max_attempts": 5, "mode": "adaptive"}, connect_timeout=5, read_timeout=15)` across all AWS SDK clients.

## Post-Remediation Status
See [docs/well-architected-after.md](docs/well-architected-after.md) for the verified post-remediation assessment and live AWS `eu-north-1` verification evidence.
