# CIS Control Mapping — 2-Tier Application

## Architecture Reference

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
```

Supporting services: IAM, S3 (for logs), CloudTrail.

---

## Control Mapping

| CIS Control | Description | AWS Service | Status | Evidence / Remediation |
|---|---|---|---|---|
| CIS 1.4 | No root user access keys active | IAM | ⚠️ Unknown | Check: `aws iam get-account-summary \| grep AccountAccessKeysPresent` — value must be `0`. If keys exist: IAM Console → Root account → Security credentials → Delete all access keys. |
| CIS 1.5 | MFA enabled for root user | IAM | ❌ Not compliant | Root MFA is disabled by default on new accounts. Action: Sign in as root → IAM Console → Security credentials → Assign MFA device (virtual or hardware). Takes ~15 min. |
| CIS 1.10 | MFA enabled for all IAM users with console access | IAM | ❌ Not compliant | Fresh accounts typically have IAM users with no MFA. Check: `aws iam generate-credential-report && aws iam get-credential-report` — review `mfa_active` column. Enable MFA per user or enforce via IAM policy denying actions until MFA is present. |
| CIS 1.16 | IAM policies attached only to groups or roles (not directly to users) | IAM | ⚠️ Unknown | Check: `aws iam get-account-authorization-details \| grep -i userpolicies`. Remediation: Create IAM groups by function (dev, ops, readonly), attach policies to groups, add users to groups. Remove any inline user policies. |
| CIS 2.1.1 | S3 Block Public Access enabled (account level) | S3 | ⚠️ Unknown | Check: `aws s3control get-public-access-block --account-id <ACCOUNT_ID>`. All four block settings should be `true`. If not: S3 Console → Block Public Access → Enable all. This protects the S3 log bucket from accidental exposure. |
| CIS 3.1 | CloudTrail enabled in all regions | CloudTrail | ❌ Not compliant | A fresh AWS account does not have CloudTrail enabled by default. Action: `aws cloudtrail create-trail --name mgmt-events-trail --s3-bucket-name <log-bucket> --is-multi-region-trail` then `aws cloudtrail start-logging --name mgmt-events-trail`. Ensure the S3 bucket has a bucket policy restricting access. |
| CIS 3.2 | CloudTrail log file validation enabled | CloudTrail | ❌ Not compliant | Log file validation detects tampering. When creating the trail add `--enable-log-file-validation` flag, or update existing: `aws cloudtrail update-trail --name mgmt-events-trail --enable-log-file-validation`. Validation uses SHA-256 hash chaining. |
| CIS 4.1 | CloudWatch alarm for unauthorized API calls | CloudWatch + CloudTrail | ❌ Not compliant | Requires CloudTrail → CloudWatch Logs integration plus a metric filter. Steps: (1) Send CloudTrail to a CloudWatch Log Group, (2) Create metric filter on `errorCode` = `AccessDenied` or `UnauthorizedOperation`, (3) Create alarm when count > 1 in 5 min, (4) Attach to SNS topic for alerting. |
| CIS 4.3 | CloudWatch alarm for root account usage | CloudWatch + CloudTrail | ❌ Not compliant | Root usage should be near-zero after initial setup. Create a metric filter on `userIdentity.type = Root` and `eventType != AwsServiceEvent`, then alarm on count > 0. Any root login should page on-call immediately. |
| CIS 5.1 | No security group allows unrestricted inbound SSH (port 22) | EC2 / VPC Security Groups | ⚠️ Unknown | Check: `aws ec2 describe-security-groups --filters Name=ip-permission.from-port,Values=22 Name=ip-permission.cidr,Values=0.0.0.0/0`. Remediation: Remove the `0.0.0.0/0` SSH rule. Use AWS Systems Manager Session Manager for shell access instead — no port 22 needed. If SSH is required, restrict source to a corporate IP CIDR or VPN endpoint. |
| CIS 5.3 | Default VPC security group restricts all traffic | VPC | ⚠️ Unknown | The default SG in a new VPC allows all inbound from itself. Check: `aws ec2 describe-security-groups --filters Name=group-name,Values=default`. Remediation: Remove all inbound and outbound rules from the default SG. Use explicitly named SGs for ALB, EC2, and RDS with least-privilege rules only. |

---

## Architecture-Specific Security Notes

| Layer | Key Controls |
|---|---|
| ALB | Restrict inbound to HTTPS (443) only; use ACM certificate; enable access logging to S3 |
| EC2 (private subnet) | No public IP; inbound only from ALB SG on app port; outbound via NAT Gateway only |
| RDS (private subnet) | Inbound only from EC2 SG on port 5432; encryption at rest (CIS 2.3.x); automated backups enabled |
| S3 log bucket | Block public access; server-side encryption; bucket policy allows only CloudTrail and ALB to write |
| IAM | Use EC2 instance roles (not access keys on the instance); enforce least privilege per service |
