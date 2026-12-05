
# Lab 02 - AWS IAM Fundamentals

## 1. Objective

Implement and validate identity and access management controls
within an AWS environment using IAM users, groups, managed
policies, multi-factor authentication, and service roles.

## 2. Business Scenario

ABC Company requires a Cloud Security Analyst to monitor its
AWS infrastructure without granting unnecessary administrative
privileges. The company also requires a secure authentication
mechanism for future EC2 workloads accessing Amazon S3.

## 3. Tools and Services

- AWS Identity and Access Management (IAM)
- AWS Management Console
- IAM Policy Simulator
- AWS Security Token Service (STS)
- Multi-Factor Authentication (MFA)

## 4. IAM Group Configuration

Created a dedicated IAM group named `Security-Analysts`
and attached the AWS-managed `SecurityAudit` policy
to provide security-related visibility.

![Security Analyst Group](../screenshots/day-02/01-security-analyst-group.png)

## 5. IAM User and Permission Inheritance

Created an IAM user named `Cloud-Analyst-01` and assigned
the user to the `Security-Analysts` group.

Verified that the user inherited the SecurityAudit policy
through group membership.

![Inherited Permissions](../screenshots/day-02/02-analyst-inherited-permissions.png)

## 6. Multi-Factor Authentication

Configured MFA for the newly created IAM user and verified
successful authentication through a separate browser session.

![Analyst MFA](../screenshots/day-02/03-analyst-mfa-enabled.png)

## 7. Permission Validation

Verified the analyst's ability to access authorized
security-related information.

![Allowed Access](../screenshots/day-02/04-analyst-allowed-access.png)

Used the IAM Policy Simulator to evaluate administrative
actions without modifying actual AWS resources.

| IAM Action | Simulation Result |
|---|---|
| iam:ListUsers | Allowed |
| iam:CreateUser | Implicitly Denied |
| iam:DeleteUser | Implicitly Denied |
| iam:AttachUserPolicy | Implicitly Denied |

![Permission Simulation](../screenshots/day-02/05-analyst-permission-simulation.png)

The results demonstrated that the analyst could inspect IAM
users but could not perform the tested administrative actions.

## 8. IAM Service Role

Created an IAM role named `ABC-EC2-S3-ReadOnly` with
the AWS-managed `AmazonS3ReadOnlyAccess` policy.

![Role Permissions](../screenshots/day-02/06-ec2-role-permissions.png)

Configured the trust relationship to allow the EC2 service
to assume the role through AWS STS.

![Role Trust Policy](../screenshots/day-02/07-ec2-role-trust-policy.png)

This configuration enables future EC2 workloads to obtain
temporary credentials instead of relying on hardcoded
long-term access keys.

## 9. Security Principles Demonstrated

- Principle of Least Privilege
- Role-Based Access Control (RBAC)
- Separation of Duties
- Default Deny
- Implicit Denial
- Multi-Factor Authentication
- Temporary Security Credentials
- Permission Validation

## 10. Production Security Considerations

- Prefer federated workforce identities and temporary
  credentials over long-lived IAM user credentials.
- Restrict workload permissions to specific required resources.
- Regularly review IAM permissions and group memberships.
- Monitor identity-related activity through AWS CloudTrail.
- Avoid storing permanent credentials within applications.

## 11. Conclusion

Successfully implemented group-based access control,
configured MFA, validated IAM permission boundaries
through policy simulation, and established a service role
for future EC2-to-S3 communication.

The lab demonstrated foundational AWS identity security
controls and permission management techniques.

The service role was configured but not tested against
a running EC2 instance. The AWS-managed policies provide
broader access than a production least-privilege design
may require.
