# awx-eks-operations

AWX automation repository for validating and operating Amazon EKS clusters through the Kubernetes API.

## Purpose

This repo proves the EKS operating model:

```text
GitLab pipeline
  -> central AWX configure template
  -> AWX job template
  -> ee-aws-kubernetes
  -> AWS IAM assume role
  -> aws eks update-kubeconfig
  -> kubectl / helm / kubernetes.core
```

No static kubeconfig is stored in GitLab or AWX.

## Required Execution Environment

AWX job templates use:

```text
ee-aws-kubernetes
```

That EE is owned by:

```text
infra_team/automation/ee-aws-kubernetes
```

## AWX Resources

AWX resources are declared in:

```text
awx/team_vars.yml
```

The shared GitLab pipeline launches the trusted central AWX job template:

```text
central-awx-configure-resources
```

The central template creates or updates:

- AWX Project: `awx-eks-operations`
- AWX Inventory: `midh-dev-eks-control`
- AWX Credential: `awx-eks-operations-assume-role`
- AWX Job Template: `awx-eks-operations-validate`
- AWX Job Template: `awx-eks-operations-bootstrap`
- AWX Job Template: `awx-eks-operations-helm-release`

## Playbooks

```text
playbooks/eks_validate.yml       # validate AWS, kubeconfig, kubectl, and Kubernetes API access
playbooks/eks_bootstrap.yml      # create controlled platform namespace resources
playbooks/eks_helm_release.yml   # dry-run/apply/remove Helm releases
```

Shared task:

```text
playbooks/tasks/eks_kubeconfig.yml
```

That task generates kubeconfig at runtime using:

```bash
aws eks update-kubeconfig
```

## Required CI/CD Variables

These should be inherited from the `infra_team/automation` GitLab group when possible:

```text
AWX_HOST
AWX_USERNAME
AWX_PASSWORD
AWX_SCM_CREDENTIAL_NAME
AWX_BASE_AWS_CREDENTIAL_NAME
AWS_DEFAULT_REGION
```

This repo or the owning group must provide:

```text
AWS_ASSUME_ROLE_ARN
```

For the current dev EKS cluster, `AWS_ASSUME_ROLE_ARN` should be the Terraform output:

```text
platform_admin_role_arn
```

from:

```text
cloud_team/tf-live/midh-dev-eks
```

## AWS Trust Requirement

The EKS platform admin role must trust the AWX base AWS principal so AWX can assume it.

In Terraform, set `TF_VAR_platform_admin_trusted_principal_arns` on the EKS live stack to include the AWX base IAM user or role ARN if it is not already trusted.

The role must also be configured as an EKS access entry, which is handled by the EKS live stack.

## AWX Credential Model

The job template receives two credentials:

```text
<AWX_BASE_AWS_CREDENTIAL_NAME>
awx-eks-operations-assume-role
```

The custom `AWS Assume Role Profile` credential injects an AWS config profile. The playbooks use:

```text
AWS_PROFILE=awx-eks-admin
AWS_SDK_LOAD_CONFIG=1
```

## GitLab Pipeline

This repo uses the shared AWX app pipeline:

```yaml
include:
  - project: infra_team/platform-pipelines
    ref: main
    file: ansible/awx-app.yml
```

Pipeline flow:

```text
validate awx/team_vars.yml
  -> launch central-awx-configure-resources
  -> sync AWX project
  -> manual launch of awx-eks-operations-validate
```

## Helm Operations

The Helm playbook is intentionally guarded. It defaults to:

```text
helm_release_state=dry_run
```

To apply a release, launch with:

```yaml
helm_release_state: present
helm_release_name: example
helm_chart_ref: ./charts/example
helm_namespace: platform-system
```

To remove a release:

```yaml
helm_release_state: absent
helm_release_name: example
helm_namespace: platform-system
```
