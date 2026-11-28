# Post-Remediation AWS Well-Architected Assessment (AFTER — Sanitized Public Copy)

- **Run ID**: `war-20261127-104700-rel-after` (updated with live CMK + CloudWatch Alarm→SNS verification on `2026-11-28`)
- **Skill Used**: Official `aws/agent-toolkit-for-aws` `aws-well-architected-review` (v4, Reliability Pillar); canonical BP IDs (`REL02-BP01`, `REL05-BP03`, `REL06-BP01`, `REL06-BP03`) verified against live `docs.aws.amazon.com/wellarchitected/latest/reliability-pillar`
- **Live AWS Stack**: `revertproof-hackathon` (`eu-north-1`, Account `<AWS_ACCOUNT_ID>`) — **`UPDATE_COMPLETE`**

---

## Before vs. After Comparison (Reliability Pillar)

| Metric / Finding | BEFORE (`docs/well-architected-before.md`) | AFTER (`docs/well-architected-after.md`) | Verified Proof |
|---|---|---|---|
| **Reliability Pillar Score** | `3 / 5` | **`4 / 5`** | All 3 "Do First" findings remediated & deployed |
| **Critical Findings** | `1` (`REL-01`) | **`0`** | S3 Gateway Endpoint live in `eu-north-1` |
| **REL-01 (`REL02-BP01`)** | `Not Implemented` (Critical) | **REMEDIATED** | `S3GatewayEndpoint` (`<REDACTED_VPCE_ID>`) attached to `PrivateRouteTable` with least-privilege bucket policy |
| **REL-02 (`REL06-BP01`, `REL06-BP03`)** | `Partially Implemented` (High) — no `AlarmActions`, banking-only, no RDS alarms | **REMEDIATED & LIVE-TESTED** | Customer-Managed KMS Key (`AlertsKmsKey`, rotation enabled) + encrypted SNS topic (`revertproof-reliability-alerts`) + `aws:SourceAccount` policy wired to `DeploymentBlockedAlarm` (`Domain=all`), `RDSLowStorageAlarm`, and `RDSHighCPUAlarm`. Live `OK → ALARM` test caught AWS-managed `alias/aws/sns` KMS permission failure and confirmed `Successfully executed action` after switching to `AlertsKmsKey`. |
| **REL-04 (`REL05-BP03`)** | `Partially Implemented` (High) — default `boto3` clients | **REMEDIATED** | Shared `get_aws_client_config()` enforces `retries={"max_attempts": 5, "mode": "adaptive"}`, `connect_timeout=5`, `read_timeout=15` across Secrets Manager, S3, and CloudWatch |
| **Automated Test Suite** | 28 passed | **30 passed** (`ruff check` clean) | Includes `tests/test_aws_reliability.py` + full PostgreSQL verification |

---

## Sanitized Live AWS Verification Summary (`eu-north-1`)
- **CloudFormation Stack:** `revertproof-hackathon` — `UPDATE_COMPLETE`
- **Private Amazon RDS PostgreSQL 16:** `<REDACTED_RDS_ENDPOINT>` (private subnets, encrypted, `rds.force_ssl=1`)
- **S3 Gateway VPC Endpoint:** `<REDACTED_VPCE_ID>`
- **Customer-Managed KMS Key + SNS Alerts Topic:** `arn:aws:sns:eu-north-1:<AWS_ACCOUNT_ID>:revertproof-reliability-alerts`
- **Amazon S3 Evidence Bucket:** `<REDACTED_S3_BUCKET>` (SSE-AES256, TLS-only, Public Access Blocked — live JSON & HTML reports verified)
- **AWS CodeBuild Project:** `revertproof-safety-gate`

## Remaining Planned Hardening
- `REL-03` (Multi-AZ RDS parameter) and `REL-06` (PostgreSQL metadata store replacing local SQLite `StateStore`) remain in the roadmap for multi-team enterprise rollout.
