# Preserved Pre-Remediation Assessment (BEFORE — Sanitized Public Copy)

> Sanitized public summary of run `war-20261127-103100-rel` executed using the official `aws/agent-toolkit-for-aws` `aws-well-architected-review` (v4, Reliability Pillar) against live stack `revertproof-hackathon` (`eu-north-1`). Account IDs and sensitive resource suffixes are redacted.

See [aws-well-architected-review-report.md](../aws-well-architected-review-report.md) for the full sanitized BEFORE report.

## Pre-Remediation Reliability Findings
- **REL-01 (Critical — `REL02-BP01`):** `PrivateRouteTable` (`revertproof-stack.yaml:70-89`) lacked an S3 Gateway Endpoint for `SafetyGateCodeBuild` running in private subnets.
- **REL-02 (High — `REL06-BP01`, `REL06-BP03`):** `DeploymentBlockedAlarm` (`revertproof-stack.yaml:223-239`) had no `AlarmActions` (no SNS notification topic), only monitored `Domain=banking`, and no RDS health alarms (`FreeStorageSpace`, `CPUUtilization`) existed.
- **REL-03 (High — `REL10-BP01`):** `IsolatedTestRDS` (`revertproof-stack.yaml:150-171`) runs Single-AZ (`MultiAZ` unset).
- **REL-04 (High — `REL05-BP03`):** `src/revertproof/aws_integration.py:32,57,98` used default `boto3.client(...)` without explicit timeouts or adaptive retry backoff.
- **Overall Pre-Remediation Reliability Score:** `3 / 5` (`1 Critical`, `3 High`)
