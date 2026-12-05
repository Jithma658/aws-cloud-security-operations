
# Lab 01 - AWS Account Security and CLI Authentication

## Objective

Establish a secure AWS lab environment by implementing account security controls, billing monitoring, and temporary CLI authentication.

## Tasks Completed

### 1. Root Account Security

- Verified that MFA is enabled for the AWS root user.
- Confirmed that no active root access keys exist.
- Reviewed IAM dashboard security recommendations.

![Root Account Security](../screenshots/day-01/01-root-account-security.png)

### 2. Billing Protection

- Configured a monthly AWS budget of $25.
- Configured an early spending notification budget.
- Established billing monitoring to reduce the risk of unexpected expenses.

Budget notifications do not automatically prevent additional charges.

![AWS Budget Protection](../screenshots/day-01/02-aws-budget-protection.png)

### 3. IAM Security Review

Reviewed an existing administrative IAM user and confirmed:

- MFA is enabled.
- No permanent access keys exist.
- Administrative permissions are inherited through an IAM group.

Identified broad administrative privileges as unsuitable for routine security monitoring. Restricted analyst permissions will be implemented in subsequent labs.

### 4. AWS CLI Installation and Authentication

Installed AWS CLI v2 on Windows 11.

Verified installation:

    aws --version

Authenticated using browser-based temporary credentials:

    aws login

Verified the authenticated identity:

    aws sts get-caller-identity

![AWS CLI Authentication](../screenshots/day-01/03-aws-cli-authentication.png)

### 5. CLI Connectivity and Permission Verification

Executed the following read-only commands:

    aws iam list-users
    aws s3 ls
    aws configure get region

Confirmed successful AWS API connectivity and the configured AWS region.

## Security Concepts Demonstrated

- Root account protection
- Multi-factor authentication
- Authentication versus authorization
- Group-based permission inheritance
- Temporary security credentials
- AWS Security Token Service (STS)
- Amazon Resource Names (ARNs)
- Cloud cost monitoring

## Results

Successfully established an AWS lab environment with MFA-protected identities, billing monitoring, and temporary CLI authentication without creating permanent access keys.

## Lessons Learned

- Root accounts should not be used for routine administrative operations.
- Temporary credentials reduce the risks associated with long-lived access keys.
- IAM users can inherit permissions through group membership.
- Administrative access should be separated from routine security monitoring.
- Budget alerts provide spending visibility but do not enforce spending limits.

## Next Lab

IAM Fundamentals - Users, Groups, Roles, and Policies.
