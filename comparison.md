
# Secrets Manager vs Vault Comparison

| Feature                      | AWS Secrets Manager | HashiCorp Vault    |
| ---------------------------- | ------------------- | ------------------ |
| **Cost**               | $0.40/secret/month  | Free (self-hosted) |
| **Automatic Rotation** | ✅ RDS, Redshift    | ✅ Dynamic secrets |
| **Dynamic Secrets**    | ❌                  | ✅                 |
| **Multi-Cloud**        | AWS only            | ✅ AWS, Azure, GCP |
| **Encryption**         | AWS KMS             | Built-in           |
| **Audit Logging**      | CloudTrail          | Built-in audit log |
| **Management**         | Fully managed       | Self-managed       |

## Recommendation

- **AWS Secrets Manager:** For AWS-only workloads, RDS rotation
- **Vault:** For multi-cloud, dynamic secrets, advanced use cases
