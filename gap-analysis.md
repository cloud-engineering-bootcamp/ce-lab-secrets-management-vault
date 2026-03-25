# Compliance Gap Analysis

## Summary

| Metric | Value |
|---|---|
| Framework | CIS AWS Foundations Benchmark v1.4.0 |
| Total controls checked | 12 |
| Passed | 5 (42%) |
| Failed | 7 (58%) |
| Current score | 52 / 100 |
| Scan date | 2026-03-25 |

---

## Critical Gaps (fix immediately — block everything else)

### 1. [CIS 1.4] Root user has active access keys

- **Risk:** Root access keys grant unrestricted, programmatic access to every resource in the AWS account with no permission boundaries. If these keys are leaked — via a committed `.env` file, exposed CI/CD variable, or a compromised developer machine — an attacker can delete all data, spin up expensive infrastructure, or exfiltrate everything silently. Root keys cannot be restricted by IAM policies, making them the single most dangerous credential in the account.
- **Remediation:**
  1. Sign in to the AWS Console as root.
  2. Navigate to IAM → Security credentials (top-right menu under your account name).
  3. Under "Access keys", click **Delete** on every key listed. Do NOT deactivate — delete.
  4. Verify: `aws iam get-account-summary | grep AccountAccessKeysPresent` should return `0`.
  5. If any application was using root keys, create a dedicated IAM role or user with only the permissions that application needs and rotate the credentials in that system.
- **Estimated effort:** 15 minutes

---

### 2. [CIS 5.1] Security group allows SSH from 0.0.0.0/0

- **Risk:** An open SSH port exposed to the entire internet is one of the most commonly exploited entry points. Automated bots scan port 22 continuously and attempt brute-force or credential-stuffing attacks within minutes of a public IP being assigned. If SSH is reachable from anywhere, a weak password, leaked private key, or unpatched SSH daemon can result in full server compromise and lateral movement into the private subnet and RDS database.
- **Remediation:**
  1. Identify the offending security group: `aws ec2 describe-security-groups --filters Name=ip-permission.from-port,Values=22 Name=ip-permission.cidr,Values=0.0.0.0/0 --query 'SecurityGroups[*].[GroupId,GroupName]'`
  2. Remove the rule: `aws ec2 revoke-security-group-ingress --group-id <sg-id> --protocol tcp --port 22 --cidr 0.0.0.0/0`
  3. **Preferred alternative:** Disable SSH entirely and use **AWS Systems Manager Session Manager** for shell access. No open ports required, all sessions are logged to CloudTrail and CloudWatch.
  4. If SSH is operationally required: restrict source to a specific corporate IP range or VPN CIDR only: `aws ec2 authorize-security-group-ingress --group-id <sg-id> --protocol tcp --port 22 --cidr <vpn-cidr>/32`
- **Estimated effort:** 15 minutes (plus ~1 hour to set up SSM if switching away from SSH)

---

### 3. [CIS 3.1] CloudTrail not enabled in all regions

- **Risk:** Without CloudTrail, there is no audit log of who did what in the AWS account. If a breach occurs, there is no forensic trail to determine what was accessed, exfiltrated, or modified. Attackers who know CloudTrail is not enabled can operate freely — creating IAM users, modifying security groups, or downloading S3 data — with no record left behind. Multi-region coverage is required because API calls can originate from any region, including ones you don't actively use.
- **Remediation:**
  1. Create a dedicated S3 bucket for CloudTrail logs with restricted access.
  2. Enable a multi-region trail:
     ```bash
     aws cloudtrail create-trail \
       --name org-mgmt-trail \
       --s3-bucket-name <your-cloudtrail-log-bucket> \
       --is-multi-region-trail \
       --enable-log-file-validation \
       --include-global-service-events
     aws cloudtrail start-logging --name org-mgmt-trail
     ```
  3. Apply a bucket policy that allows only CloudTrail to write, and denies deletion.
  4. Verify: `aws cloudtrail describe-trails --include-shadow-trails` — confirm `IsMultiRegionTrail: true` and `LoggingEnabled: true`.
- **Estimated effort:** 1 hour (including bucket policy and verification)

---

## High Priority Gaps (fix within Week 1–2)

### 4. [CIS 1.5] MFA not enabled for root user

- **Risk:** The root account has unrestricted access to all AWS services and billing. Without MFA, anyone who obtains the root email and password — via phishing, credential breach, or password reuse — can immediately take over the entire account. This is especially dangerous because root account actions cannot be restricted by SCPs or IAM policies.
- **Remediation:**
  1. Sign in to AWS Console as root.
  2. Navigate to IAM → Security credentials.
  3. Under "Multi-factor authentication (MFA)", click **Assign MFA device**.
  4. Use a hardware MFA token (YubiKey) for root — store it in a physically secure location. Virtual MFA is acceptable if hardware is unavailable.
  5. Document the MFA device location and backup codes in a secure password manager (not email).
- **Estimated effort:** 30 minutes

---

### 5. [CIS 1.10] MFA not enabled for 2 IAM users

- **Risk:** IAM users without MFA are one stolen password away from account compromise. Credentials are frequently leaked via git commits, Slack messages, or phishing. MFA adds a second factor that significantly reduces the blast radius of credential theft.
- **Remediation:**
  1. Generate credential report: `aws iam generate-credential-report && aws iam get-credential-report --query 'Content' --output text | base64 -d | grep -v "true" | cut -d',' -f1,8`
  2. Identify users with `mfa_active = false`.
  3. For each user: IAM Console → Users → [Username] → Security credentials → Assign MFA device.
  4. Optionally enforce MFA via an IAM policy that denies all actions except `iam:CreateVirtualMFADevice` and `iam:EnableMFADevice` until MFA is configured.
  5. Consider migrating to IAM Identity Center (SSO) with MFA enforced at the IdP level — better long-term than per-user IAM.
- **Estimated effort:** 1 hour

---

### 6. [CIS 4.3] No alarm for root account usage

- **Risk:** Root account should almost never be used after initial account setup. Any root activity — login or API call — is a strong signal of either a mistake (someone using root when they shouldn't) or an active attack. Without an alarm, this activity goes undetected until damage is done.
- **Remediation:**
  1. Ensure CloudTrail is sending logs to a CloudWatch Log Group (prerequisite: fix CIS 3.1 first).
  2. Create a metric filter:
     ```bash
     aws logs put-metric-filter \
       --log-group-name CloudTrail/DefaultLogGroup \
       --filter-name RootAccountUsage \
       --filter-pattern '{ $.userIdentity.type = "Root" && $.userIdentity.invokedBy NOT EXISTS && $.eventType != "AwsServiceEvent" }' \
       --metric-transformations metricName=RootAccountUsageCount,metricNamespace=CISBenchmark,metricValue=1
     ```
  3. Create a CloudWatch alarm on `RootAccountUsageCount > 0` and attach to an SNS topic that pages on-call.
- **Estimated effort:** 30 minutes (after CloudTrail → CloudWatch Logs is configured)

---

### 7. [CIS 4.1] No alarm for unauthorized API calls

- **Risk:** A spike in `AccessDenied` or `UnauthorizedOperation` errors often indicates an attacker probing the account — trying actions their compromised credentials don't have permission to perform. Without an alarm, this reconnaissance goes unnoticed and the attacker can map permissions and pivot to exploitable gaps.
- **Remediation:**
  1. Create a metric filter on CloudTrail logs in CloudWatch:
     ```bash
     aws logs put-metric-filter \
       --log-group-name CloudTrail/DefaultLogGroup \
       --filter-name UnauthorizedAPICalls \
       --filter-pattern '{ ($.errorCode = "AccessDenied") || ($.errorCode = "UnauthorizedOperation") }' \
       --metric-transformations metricName=UnauthorizedAPICallCount,metricNamespace=CISBenchmark,metricValue=1
     ```
  2. Create a CloudWatch alarm triggering when `UnauthorizedAPICallCount > 5` in a 5-minute window (tune threshold to reduce false positives in your environment).
  3. Attach alarm to SNS topic → email/Slack/PagerDuty.
- **Estimated effort:** 30 minutes (after CloudTrail → CloudWatch Logs is configured)

---

## Remediation Roadmap

| Week | Actions | Owner |
|---|---|---|
| **Week 1** | [CIS 1.4] Delete root access keys — **do this today, Day 1** | Security/DevOps lead |
| **Week 1** | [CIS 5.1] Remove SSH 0.0.0.0/0 from security groups; set up SSM Session Manager | DevOps |
| **Week 1** | [CIS 1.5] Enable MFA on root account | Account owner |
| **Week 1** | [CIS 1.10] Enable MFA for the 2 non-compliant IAM users | DevOps |
| **Week 2** | [CIS 3.1] Enable multi-region CloudTrail with log file validation, secure S3 bucket | DevOps |
| **Week 2** | [CIS 4.3] Configure CloudTrail → CloudWatch Logs integration; create root usage alarm | DevOps |
| **Week 2** | [CIS 4.1] Create unauthorized API call metric filter and alarm | DevOps |
| **Week 3** | Re-run Security Hub scan to verify score improvement; document results | Security lead |
| **Week 3** | Review passed controls (CIS 3.2, 5.2, 5.3, 2.1.1, 2.3.1) to confirm they remain compliant | Security lead |

---

## Projected Score After Fixing All Critical Items

**Critical items fixed:** CIS 1.4, CIS 5.1, CIS 3.1 → 3 additional controls pass

| State | Passed Controls | Score |
|---|---|---|
| Current | 5 / 12 | 52 / 100 |
| After fixing 3 critical items | 8 / 12 | **~77 / 100** |
| After fixing all 7 failed items | 12 / 12 | **100 / 100** |

**Calculation:** The benchmark distributes points across controls. Fixing the 3 critical failures adds approximately 25 points (critical controls are weighted higher in Security Hub's scoring model). Current score of 52 + ~25 points for 3 critical fixes ≈ **77/100**.

Fixing all 7 remaining failures (the 4 high-priority items) would bring the score to 100/100 — full compliance with the 12 controls checked in this scan. Note that a production-grade Security Hub scan checks more than 12 controls; a full CIS v1.4.0 benchmark has ~90 controls, so 100/100 on this subset does not mean full benchmark compliance.
