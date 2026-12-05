
# AWS Cloud Security Operations

## Project Overview

A hands-on cloud security project designed to demonstrate practical skills in securing, monitoring, and investigating AWS cloud environments.

This project focuses on implementing security best practices, identity and access management, infrastructure protection, threat detection, and incident response.

## Project Objectives

- Implement AWS account security best practices.
- Configure IAM identities, roles, and least-privilege policies.
- Secure AWS network, compute, and storage resources.
- Implement security logging and monitoring.
- Investigate cloud security findings.
- Identify and remediate security misconfigurations.
- Explore infrastructure automation using Terraform.

## Technologies and Tools

- Amazon Web Services (AWS)
- AWS CLI v2
- AWS IAM
- Amazon EC2
- Amazon VPC
- Amazon S3
- AWS CloudTrail
- Amazon CloudWatch
- Amazon GuardDuty
- AWS Security Hub
- AWS Config
- Amazon Inspector
- Terraform

## Lab Progress

| Lab | Description | Status |
|---|---|---|
| 01 | AWS Account Security and CLI Authentication | Completed |
| 02 | IAM Fundamentals | Completed |
| 03 | Least Privilege and Permission Testing | Completed |
| 04 | VPC and Network Security | Planned |
| 05 | EC2 Security | Planned |
| 06 | S3 Security | Planned |
| 07 | CloudTrail Logging | Planned |
| 08 | CloudWatch Monitoring | Planned |
| 09 | GuardDuty Threat Detection | Planned |
| 10 | Security Hub | Planned |
| 11 | AWS Config and Inspector | Planned |
| 12 | Terraform Security Deployment | Planned |

## Lab Documentation

- [Lab 01 - AWS Account Security](labs/01-account-security.md)

### Lab 02 — AWS IAM Fundamentals

- IAM user and group management
- Group-based permission inheritance
- Multi-factor authentication
- IAM Policy Simulator
- Allowed and implicitly denied permissions
- IAM service roles and trust relationships
- Temporary security credentials

[View Lab 02 Documentation](labs/02-iam-fundamentals.md)

### Lab 03 — IAM Policies and Least Privilege

- Customer-managed IAM policy development
- JSON policy structure and ARN syntax
- Excessive permission identification and remediation
- Resource-level and action-level access restrictions
- Explicit Deny and policy conflict validation
- Conditional access using aws:SecureTransport
- Encryption in transit enforcement
- Blast radius reduction

[View Lab 03 Documentation](labs/03-iam-policies-least-privilege.md)


## Security Practices

- Multi-factor authentication (MFA)
- Temporary CLI credentials
- Non-root administrative access
- Least-privilege access controls
- Billing monitoring and cost management
- Secure handling of credentials

## Environment

- AWS Region: US East (N. Virginia) - us-east-1
- Operating System: Windows 11
- Command Line: PowerShell
- AWS CLI: Version 2

## Disclaimer

All exercises are conducted in a personal AWS lab environment for educational and professional development purposes.

No production systems or third-party resources are targeted.
