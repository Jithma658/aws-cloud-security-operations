
# Lab 03 - IAM Policies and Least Privilege

## 1. Objective

Design, implement, and validate customer-managed AWS IAM
policies to enforce least privilege, resource-level access
restrictions, explicit denial, and conditional access controls.

## 2. Business Scenario

ABC Company identified excessive S3 permissions assigned
to an EC2 application role. The application required read
access to a designated company bucket but had broader
S3 read permissions than necessary.

Additional security requirements included preventing
unauthorized object deletion and enforcing encrypted
communication.

## 3. Tools and Services

- AWS Identity and Access Management (IAM)
- AWS Management Console
- IAM Policy Simulator
- Amazon S3
- JSON
- Amazon Resource Names (ARNs)

## 4. Custom IAM Policy Development

Created a customer-managed policy named
`ABC-S3-CompanyFiles-ReadOnly`.

The policy grants:

- s3:ListBucket on the designated company bucket.
- s3:GetObject on objects within the designated bucket.

![Custom S3 Policy](../screenshots/day-03/01-custom-s3-policy.png)

## 5. Excessive Permission Remediation

Reviewed the existing EC2 application role,
`ABC-EC2-S3-ReadOnly`, and identified the broad
resource scope of AmazonS3ReadOnlyAccess.

### Before Remediation

![Before Remediation](../screenshots/day-03/02-role-before-remediation.png)

Attached the custom resource-specific policy and
removed the broader AWS-managed policy.

### After Remediation

![After Remediation](../screenshots/day-03/03-role-after-remediation.png)

This reduced the potential blast radius of compromised
workload credentials.

## 6. Resource-Level Permission Validation

Used the IAM Policy Simulator to validate access to
authorized and unauthorized S3 resources.

| Action | Company Files | HR Records |
|---|---|---|
| GetObject | Allowed | Implicitly Denied |
| PutObject | Implicitly Denied | Implicitly Denied |
| DeleteObject | Implicitly Denied | Implicitly Denied |

### Authorized Resource

![Authorized Resource](../screenshots/day-03/04-authorized-resource-simulation.png)

### Unauthorized Resource

![Unauthorized Resource](../screenshots/day-03/05-unauthorized-resource-simulation.png)

## 7. Explicit Deny Implementation

Created and attached a customer-managed policy named
`ABC-S3-DenyCompanyFileDeletion`.

The policy explicitly denies:

- s3:DeleteObject
- s3:DeleteObjectVersion

![Explicit Deny Policy](../screenshots/day-03/06-explicit-deny-policy.png)

Introduced a temporary full-access policy within the
IAM Policy Simulator to demonstrate conflicting
Allow and Deny permissions.

| Action | Simulation Result |
|---|---|
| GetObject | Allowed |
| PutObject | Allowed |
| DeleteObject | Explicitly Denied |
| DeleteObjectVersion | Explicitly Denied |

![Explicit Deny Simulation](../screenshots/day-03/07-explicit-deny-simulation.png)

The simulation demonstrated that an applicable
Explicit Deny overrides an Allow.

The temporary full-access policy was not attached
to the actual IAM role.

## 8. Conditional Access Controls

Created and attached a customer-managed policy named
`ABC-S3-RequireSecureTransport`.

Used the aws:SecureTransport condition key to deny
insecure S3 requests against the designated bucket
and its objects.

![Conditional Policy](../screenshots/day-03/08-conditional-iam-policy.png)

### Insecure Transport Test

- Action: s3:GetObject
- aws:SecureTransport: false
- Result: Explicitly Denied

![Insecure Transport](../screenshots/day-03/09-insecure-transport-denied.png)

### Secure Transport Test

- Action: s3:GetObject
- aws:SecureTransport: true
- Result: Allowed

![Secure Transport](../screenshots/day-03/10-secure-transport-allowed.png)

## 9. Final IAM Role Configuration

Role: ABC-EC2-S3-ReadOnly

| Attached Policy | Security Purpose |
|---|---|
| ABC-S3-CompanyFiles-ReadOnly | Resource-specific read access |
| ABC-S3-DenyCompanyFileDeletion | Explicit deletion protection |
| ABC-S3-RequireSecureTransport | Encrypted transport enforcement |

## 10. Security Principles Demonstrated

- Principle of Least Privilege
- Defense in Depth
- Resource-Level Access Control
- Action-Level Access Control
- Implicit and Explicit Denial
- Conditional Access Control
- Blast Radius Reduction
- Encryption in Transit
- Permission Remediation and Validation

## 11. Production Considerations and Limitations

- Review IAM permissions regularly.
- Use IAM Access Analyzer to identify access risks.
- Restrict workload permissions to required resources.
- Consider S3 bucket policies for broader enforcement
  of encrypted transport requirements.
- Monitor IAM policy modifications through CloudTrail.

This lab used hypothetical S3 resources and IAM Policy
Simulator tests. No live EC2-to-S3 communication or
actual object deletion was performed.

## 12. Conclusion

Successfully remediated excessive workload permissions,
implemented resource-specific IAM policies, validated
explicit denial, and enforced conditional access controls
through policy simulation.

This lab demonstrates foundational cloud security
engineering, IAM policy development, and security
misconfiguration remediation.
