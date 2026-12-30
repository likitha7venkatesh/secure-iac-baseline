# secure-iac-baseline
# Secure Infrastructure as Code (IaC) Baseline

A minimal Terraform security baseline demonstrating shift-left cloud security controls and automated policy-as-code scanning with Checkov in GitHub Actions.

## Security Controls Implemented
- **Private by Default:** Blocks all public ACLs and policies via `aws_s3_bucket_public_access_block`.
- **Encryption at Rest:** Enforces AES-256 server-side encryption.
- **Data Protection:** Enables bucket versioning to guard against accidental deletion or overwriting.
- **Automated Policy-as-Code (`.github/workflows/iac-security.yml`):** Runs Checkov against all Terraform files on every push and pull request.
