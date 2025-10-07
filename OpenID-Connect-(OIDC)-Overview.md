OIDC transforms GitHub Actions from a secret-based model to a trust-based federation model, enabling secure, automated, and scalable CI/CD pipelines without long-term credentials.

***

# Introduction: Why Use OIDC for GitHub Actions

When GitHub Actions need to access cloud resources—such as AWS, Azure, or GCP—they must authenticate securely. Traditionally, this required storing long-lived access keys or service account credentials as GitHub Secrets. While this works, it creates ongoing security and maintenance risks:

* Secrets can be compromised if accidentally exposed in logs or misconfigured permissions.
* Rotation is manual and error-prone, often forgotten until credentials expire or are leaked.
* Auditability is limited, since the same secret might be shared across multiple repositories or workflows.

OpenID Connect (OIDC) offers a modern, secure alternative.
Instead of using stored credentials, GitHub can dynamically request short-lived credentials from your cloud provider at runtime. Each workflow run presents a signed OIDC token—verifiable by the provider—that confirms its identity (for example: which repo, branch, or workflow triggered the job). The cloud provider then issues temporary access tokens with fine-grained permissions and limited lifetimes (typically under one hour).

Key Benefits of Using OIDC

* No static secrets stored in GitHub—credentials are issued just-in-time.
* Automatic rotation—tokens expire after each workflow run.
* Granular trust policies—you can restrict access by repository, branch, or environment.
* Improved auditability—all token exchanges are logged by the cloud provider.
* Cross-cloud compatible—GitHub’s OIDC integration works with AWS IAM Roles, Azure Workload Identity Federation, and GCP Workload Identity Pools.

***

# How OIDC Works with AWS

In AWS, OIDC is implemented through IAM Role Federation.
Instead of using an AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY, GitHub Actions uses an OIDC token to assume a role via STS (Security Token Service). This role can then grant temporary permissions to perform actions such as deploying infrastructure or managing services.

AWS OIDC Workflow

1. GitHub Action runs in a repository that has OIDC enabled.
1. GitHub requests an OIDC token from https://token.actions.githubusercontent.com.
1. AWS IAM verifies the token against a trusted OIDC provider configuration.
1. AWS STS issues temporary credentials for the specified IAM Role.
1. The GitHub workflow uses those temporary credentials for AWS API calls (e.g., via aws-actions/configure-aws-credentials@v4).

```mermaid
flowchart TD
    A[GitHub Actions job starts] --> B[Request OIDC token from token.actions.githubusercontent.com]
    B --> C[GitHub issues signed OIDC token with standard claims]
    C --> D[AWS IAM OIDC provider configured with GitHub issuer]
    D --> E{Trust policy matches repository or branch}
    E -- No --> X[Access denied by IAM policy]
    E -- Yes --> F[STS AssumeRoleWithWebIdentity request]
    F --> G[STS validates token and issues temporary credentials]
    G --> H[GitHub configures AWS credentials using the credentials action]
    H --> I[Workflow performs AWS API calls]
    I --> J[Temporary credentials expire after short duration]

```

# Setting Up OIDC In AWS
## Identity Provider

1. Sign in to AWS as an Administrator
1. Go to IAM → Identity Providers → Add Provider
1. Select OpenID Connect
1. Enter the Provider URL & Audience, then click Add Provider<br>
Provider URL
```
https://token.actions.githubusercontent.com
```
Audience
```
sts.amazonaws.com
```
## Role
1. Go to IAM → Roles → Create Role
1. Choose Web Identity
1. Select sts.amazonaws.com (as the identity provider)
1. Select sts.amazonaws.com as the audience
1. Add the Organization name or user name
1. Optional for repository/branch names
1. Click on Next
1. Add Administration Access as the policy
1. Click on Next
1. Give the role a name
1. Click on create role

## ARN Value
Once the role has been created, copy its ARN. You’ll use this ARN in your GitHub Actions workflow to authenticate securely with AWS via OIDC.