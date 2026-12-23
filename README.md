<!-- BEGIN_DOCS -->
<a name="readme-top"></a>

# AWS Security Hub and Opsgenie

Route AWS Security Hub findings to Opsgenie using Terraform.

<!-- START_TABLE_OF_CONTENTS -->

1\. [AWS Security Hub and Opsgenie](#aws-security-hub-and-opsgenie)<br>
&nbsp;&nbsp;&nbsp;1\.1. [1. Trace a finding](#1-trace-a-finding)<br>
&nbsp;&nbsp;&nbsp;1\.2. [2. Follow a routing decision](#2-follow-a-routing-decision)<br>
&nbsp;&nbsp;&nbsp;1\.3. [3. Architecture and flow](#3-architecture-and-flow)<br>
&nbsp;&nbsp;&nbsp;1\.4. [4. Finish the Opsgenie integration](#4-finish-the-opsgenie-integration)<br>
&nbsp;&nbsp;&nbsp;1\.5. [5. Develop locally](#5-develop-locally)<br>
&nbsp;&nbsp;&nbsp;1\.6. [6. Terraform reference](#6-terraform-reference)<br>
&nbsp;&nbsp;&nbsp;1\.7. [Requirements](#requirements)<br>
&nbsp;&nbsp;&nbsp;1\.8. [Providers](#providers)<br>
&nbsp;&nbsp;&nbsp;1\.9. [Modules](#modules)<br>
&nbsp;&nbsp;&nbsp;1\.10. [Resources](#resources)<br>
&nbsp;&nbsp;&nbsp;1\.11. [Inputs](#inputs)<br>
&nbsp;&nbsp;&nbsp;1\.12. [Outputs](#outputs)<br>
&nbsp;&nbsp;&nbsp;1\.13. [7. Documents](#7-documents)<br>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- END_TABLE_OF_CONTENTS -->

## 1. Trace a finding

Start with [event rules](src/aws_cloudwatch_rules.tf), follow the [SNS subscriptions](src/aws_sns.tf), then review the [IAM trust policy](src/aws_iam.tf) and [Opsgenie integration](src/opsgenie_integration.tf).

The example defaults to `production`. Inspect [the variables](src/_variables.tf) before any deployment. Integration keys appear in webhook URLs and role conditions. Restrict access to plans, state, logs and cloud configuration. Configure a protected backend before working with real data. The local checks do not apply infrastructure.

## 2. Follow a routing decision

Consider a new, high-severity Inspector finding for an ECR image. The [Inspector rule](src/aws_cloudwatch_rules.tf) also checks the product ARN, the resource ID and the image tags. Holding those other conditions constant, `develop-latest` matches the tag filter and `release-only` does not. The rule targets `aws_sns_topic.this["sh-inspector-findings"]`. The [SNS resource](src/aws_sns.tf) prefixes the key with `opsgenie-integration-`, so the topic name is `opsgenie-integration-sh-inspector-findings`.

To follow the route locally, search the IaC without loading a backend or credentials.

```sh
git grep -n -e opsgenie-sh-findings-inspector -e sh-inspector-findings -- src/aws_cloudwatch_rules.tf
git grep -n -F 'opsgenie-integration-${each.key}' -- src/aws_sns.tf
```

Follow the rule to its entry under `targets`, then use the topic key as `each.key` in the SNS name. Delivery still depends on the configured subscription and destination.

## 3. Architecture and flow

Member accounts produce security findings and send them to Security Hub in the security account. That account is delegated to administer the security services through permissions granted in the payer (root) account. Those findings then go to Opsgenie so an alert can be opened and acted on.

<div align="center">
<img alt="architecture-0" src=".github/assets/architecture-0.png"/>
</div>

The security team can trigger a custom action in the Security Hub console so the finding is sent to Opsgenie.

<div align="center">
<img alt="architecture-1" src=".github/assets/architecture-1.png"/>
</div>

Security Hub can also detect a finding and send an event to EventBridge, which filters whether the event goes to SNS. SNS then sends the event to Opsgenie.

<div align="center">
<img alt="architecture-2" src=".github/assets/architecture-2.png"/>
</div>

## 4. Finish the Opsgenie integration

After Terraform runs, finish the Opsgenie configuration in the web interface.

> [!WARNING]
> After the Terraform project runs, finish the Opsgenie configuration in the web interface. Follow the steps below.

1. Open the integration in Opsgenie and click **Edit**.
2. Select the option to authenticate with the Amazon Security Hub account.
3. Put the role created by Terraform in the **Role ARN** field, select the Amazon Security Hub region and click **Save**.

<div align="center">
<img alt="step-1" src=".github/assets/step-1.png"/>
</div>

<div align="center">
<img alt="step-2" src=".github/assets/step-2.png"/>
</div>

<div align="center">
<img alt="step-3" src=".github/assets/step-3.png"/>
</div>

To customize alerts, edit the **Incoming** rule of the integration. The image below shows an example that creates alerts for **CRITICAL** and **HIGH** severity.

<div align="center">
<img alt="alert-rule" src=".github/assets/alert-rule.png"/>
</div>

Each alert rule can customize several elements, such as Message, Priority, Tags, Alias, Description, Entity and Notes. Edit those fields so the alert is more informative for the team.

Opsgenie also has [Dynamic fields](https://support.atlassian.com/opsgenie/docs/dynamic-fields-in-opsgenie-integrations/). Those fields customize alert properties and adjust alert conditions from updated information.

## 5. Develop locally

Install Terraform or OpenTofu, and yamllint, [Task](https://taskfile.dev/), [Lefthook](https://lefthook.dev/), [Gitleaks](https://github.com/gitleaks/gitleaks) and [actionlint](https://github.com/rhysd/actionlint).

```sh
task hooks
task check
```

Check formatting, workflow YAML and ignore rules for local plans and variable files. Provider validation is separate. See the [contribution guide](CONTRIBUTING.md) for details.

## 6. Terraform reference

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.8 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | ~> 5.70 |
| <a name="requirement_opsgenie"></a> [opsgenie](#requirement\_opsgenie) | ~> 0.6 |
| <a name="requirement_time"></a> [time](#requirement\_time) | ~> 0.12 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | 5.70.0 |
| <a name="provider_opsgenie"></a> [opsgenie](#provider\_opsgenie) | 0.6.37 |
| <a name="provider_time"></a> [time](#provider\_time) | 0.12.1 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_cw_opsgenie_sh_custom_action"></a> [cw\_opsgenie\_sh\_custom\_action](#module\_cw\_opsgenie\_sh\_custom\_action) | terraform-aws-modules/cloudwatch/aws//modules/log-group | ~> 5.6 |
| <a name="module_eventbridge"></a> [eventbridge](#module\_eventbridge) | terraform-aws-modules/eventbridge/aws | ~> 3.11 |

## Resources

| Name | Type |
|------|------|
| [aws_iam_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_role.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_securityhub_action_target.opsgenie](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/securityhub_action_target) | resource |
| [aws_sns_topic.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic) | resource |
| [aws_sns_topic_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_policy) | resource |
| [aws_sns_topic_subscription.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_subscription) | resource |
| [opsgenie_api_integration.this](https://registry.terraform.io/providers/opsgenie/opsgenie/latest/docs/resources/api_integration) | resource |
| [opsgenie_escalation.this](https://registry.terraform.io/providers/opsgenie/opsgenie/latest/docs/resources/escalation) | resource |
| [opsgenie_team.this](https://registry.terraform.io/providers/opsgenie/opsgenie/latest/docs/resources/team) | resource |
| [time_static.creation](https://registry.terraform.io/providers/hashicorp/time/latest/docs/resources/static) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |
| [opsgenie_user.users](https://registry.terraform.io/providers/opsgenie/opsgenie/latest/docs/data-sources/user) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_aws_environment"></a> [aws\_environment](#input\_aws\_environment) | The environment to deploy the resources | `string` | `"production"` | no |
| <a name="input_aws_region"></a> [aws\_region](#input\_aws\_region) | AWS region to deploy the resources | `string` | `"us-east-1"` | no |
| <a name="input_opsgenie_api_key"></a> [opsgenie\_api\_key](#input\_opsgenie\_api\_key) | API Key of Opsgenie | `string` | n/a | yes |
| <a name="input_opsgenie_team_description"></a> [opsgenie\_team\_description](#input\_opsgenie\_team\_description) | Team description of Opsgenie | `string` | n/a | yes |
| <a name="input_opsgenie_team_name"></a> [opsgenie\_team\_name](#input\_opsgenie\_team\_name) | Team name of Opsgenie | `string` | n/a | yes |
| <a name="input_opsgenie_users"></a> [opsgenie\_users](#input\_opsgenie\_users) | Opsgenie list users and roles | `list(map(string))` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_aws_account_id"></a> [aws\_account\_id](#output\_aws\_account\_id) | Selected AWS Account ID |
| <a name="output_aws_region"></a> [aws\_region](#output\_aws\_region) | Details about selected AWS region |
| <a name="output_opsgenie_security_hub_role_arn"></a> [opsgenie\_security\_hub\_role\_arn](#output\_opsgenie\_security\_hub\_role\_arn) | ARN of the IAM Role created for Opsgenie Security Hub Integration |
| <a name="output_opsgenie_security_hub_role_name"></a> [opsgenie\_security\_hub\_role\_name](#output\_opsgenie\_security\_hub\_role\_name) | Name of the IAM Role created for Opsgenie Security Hub Integration |
<!-- END_TF_DOCS -->

## 7. Documents

See [CHANGELOG.md](CHANGELOG.md) for the change history. If you hit a problem, [open an issue](https://github.com/lpsm-dev/terraform-opsgenie-security-hub/issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- END_DOCS -->
