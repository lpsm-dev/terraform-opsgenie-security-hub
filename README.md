# AWS Security Hub and Opsgenie

Route AWS Security Hub findings to Opsgenie using Terraform.

## Trace a finding

Start with [event rules](src/aws_cloudwatch_rules.tf), follow the [SNS subscriptions](src/aws_sns.tf), then review the [IAM trust policy](src/aws_iam.tf) and [Opsgenie integration](src/opsgenie_integration.tf).

The example defaults to `production`. Inspect [the variables](src/_variables.tf) before any deployment. Integration keys appear in webhook URLs and role conditions. Restrict access to plans, state, logs and cloud configuration. Configure a protected backend before working with real data. The local checks do not apply infrastructure.

## Example routing decision

Consider a new, high-severity Inspector finding for an ECR image. The [Inspector rule](src/aws_cloudwatch_rules.tf) also checks the product ARN, the resource ID and the image tags. Holding those other conditions constant, `develop-latest` matches the tag filter and `release-only` does not. The rule targets `aws_sns_topic.this["sh-inspector-findings"]`. The [SNS resource](src/aws_sns.tf) prefixes the key with `opsgenie-integration-`, so the topic name is `opsgenie-integration-sh-inspector-findings`.

To follow the route locally, search the IaC without loading a backend or credentials.

```sh
git grep -n -e opsgenie-sh-findings-inspector -e sh-inspector-findings -- src/aws_cloudwatch_rules.tf
git grep -n -F 'opsgenie-integration-${each.key}' -- src/aws_sns.tf
```

Follow the rule to its entry under `targets`, then use the topic key as `each.key` in the SNS name. Delivery still depends on the configured subscription and destination.

## Local development

Install Terraform or OpenTofu, and yamllint, [Task](https://taskfile.dev/), [Lefthook](https://lefthook.dev/), [Gitleaks](https://github.com/gitleaks/gitleaks) and [actionlint](https://github.com/rhysd/actionlint).

```sh
task hooks
task check
```

Check formatting, workflow YAML and ignore rules for local plans and variable files. Provider validation is separate. See the [contribution guide](CONTRIBUTING.md) for details.

<!-- BEGIN_TF_DOCS -->
<a name="readme-top"></a>

<div align="center">

<a name="readme-top"></a>

<img alt="gif-header" src="https://github.com/lpsm-dev/lpsm-dev/blob/c887e9fbb2e72d3857d6191296c35e8b4bc637b3/.github/assets/cloud.gif" width="225"/>

**Terraform Opsgenie Security Hub**

[![Semantic Release](https://img.shields.io/badge/%20%20%F0%9F%93%A6%F0%9F%9A%80-semantic--release-e10079.svg)](https://semantic-release.gitbook.io/semantic-release/usage/configuration)
[![Commitizen friendly](https://img.shields.io/badge/commitizen-friendly-brightgreen.svg)](https://www.conventionalcommits.org/en/v1.0.0/)
[![Built with Devbox](https://jetpack.io/img/devbox/shield_galaxy.svg)](https://jetpack.io/devbox/docs/contributor-quickstart/)

Integração do [Opsgenie](https://www.atlassian.com/software/opsgenie) + [Amazon Security Hub](https://aws.amazon.com/security-hub/) utilizando [Terraform](https://www.terraform.io/).

</div>

## Arquitetura

<div align="center">
<img alt="architecture-0" src=".github/assets/architecture-0.png"/>
</div>

No final do dia, teremos todas essas contas gerando findings de segurança e enviando para o Security Hub da conta de segurança, que é delegada para administrar os seviços de segurança a partir de um permissionamento feito na conta payer (root). A partir disso, queremos que esses findings sejam enviados para o Opsgenie para que possamos abrir um alerta e tomar as ações necessárias.

Com o alerta aberto no Opsgenie, podemos a partir dele integrar com outros serviços, como o [Jira](https://www.atlassian.com/br/software/jira), [Slack](https://slack.com/), [Teams](https://www.microsoft.com/pt-br/microsoft-teams/log-in) e etc.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Ferramentas

- O [AWS EventBridge](https://aws.amazon.com/pt/eventbridge/) é um serviço de integração de eventos. Ele permite que você capture eventos de várias fontes, incluindo serviços da AWS como o Security Hub, e os direcione para diferentes destinos, como o AWS SNS. Com o EventBridge, você pode criar regras que definem quais eventos devem ser capturados e para onde eles devem ser enviados.
- O [AWS SNS](https://aws.amazon.com/pt/sns/) é um serviço de mensagens e notificações que facilita a comunicação entre sistemas distribuídos. Ele permite que você publique mensagens para tópicos e que os assinantes desses tópicos recebam essas mensagens.
- O [Amazon Security Hub](https://aws.amazon.com/security-hub/) é um serviço que centraliza e automatiza a segurança de múltiplas contas AWS e ajuda a identificar e corrigir problemas de segurança a partir de uma interface única. Ele conecta findings de segurança de outros produtos de segurança da AWS, como Inpsector, Macie e GardDuty.
- O [Opsgenie](https://www.atlassian.com/br/software/opsgenie) é um serviço de gerenciamento de alertas que permite que você gerencie, responda e resolva incidentes de TI de forma eficiente. Ele fornece alertas em tempo real e notificações para ajudar a garantir que você esteja ciente de problemas críticos em seu ambiente.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Fluxo

### Manual Trigger

Time de segurança manualmente trigga uma custom action na interface web do Amazon Security Hub para que o finding seja enviado para o Opsgenie e um alerta seja aberto.

<div align="center">
<img alt="architecture-1" src=".github/assets/architecture-1.png"/>
</div>

### Automatic Trigger:

O Security Hub detecta um finding e envia um evento para o EventBridge, que faz uma primeira filtragem para validar se o seu evento será enviado para o SNS. Se for, o SNS envia o evento para o Opsgenie, que cria um alerta com base no evento recebido. Agora, o time de segurança acompanha e é escalado automaticamente sempre que uma nova vulnerabilidade for descoberta.

<div align="center">
<img alt="architecture-2" src=".github/assets/architecture-2.png"/>
</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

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

## Extras

Informações adicionais para que você possa configurar e utilizar a integração.

### Opsgenie Integration

> [!WARNING]  
> Após a execução do projeto Terraform, você terá que finalizar a configuração do Opsgenie pela interface web. Para isso, siga os passos abaixo.

**Step 1:**

Acesse sua integração no Opsgenie e clique no botão de "Editar".

<div align="center">
<img alt="step-1" src=".github/assets/step-1.png"/>
</div>

**Step 2:**

Selecione a opção de se autenticar com a conta do Amazon Security Hub.

<div align="center">
<img alt="step-2" src=".github/assets/step-2.png"/>
</div>

**Step 3:**

Coloque a role criada pelo Terraform no campo de "Role ARN", selecione a região do Amazon Security Hub e clique em "Salvar".

<div align="center">
<img alt="step-3" src=".github/assets/step-3.png"/>
</div>

Ao final desse processo você estará apto para receber os findings do Security Hub no Opsgenie.

### Opsgenie Alerts Rules

Para customizar seus alertas, você deverá editar a regra de "Incoming" da sua integração.

<div align="center">
<img alt="alert-rule" src=".github/assets/alert-rule.png"/>
</div>

Na imagem acima é exemplificado como você pode customizar suas regras de alerta. Nesse caso, temos:

- Criar alerta para severidade **CRITICAL**.
- Criar alerta para severidade **HIGH**.

Cada regra de alerta permite personalizar vários elementos, como:

- **Mensagem**
- **Prioridade**
- **Tags**
- **Alias**
- **Descrição**
- **Entidade**
- **Notas**

Ao criar uma regra, você poderar editar esses campos para que o alerta seja mais informativo e relevante para sua equipe.

Além disso, o Opsgenie possui uma feature chamada [Dynamic fields](https://support.atlassian.com/opsgenie/docs/dynamic-fields-in-opsgenie-integrations/). Esses campos são usados para:

- Personalizar propriedades (elementos) do alerta.
- Ajustar condições do alerta com base em informações atualizadas.

Usando Dynamic fields você pode criar alertas que se adaptam automaticamente às mudanças em seu ambiente.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Gostaria de contribuir? Isso é ótimo! Temos um guia de contribuição para te ajudar. Clique [aqui](CONTRIBUTING.md) para lê-lo.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Versioning

Para verificar o histórico de mudanças do projeto, acesse o arquivo [**CHANGELOG.md**](CHANGELOG.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Troubleshooting

Se você tiver algum problema, [abra uma issue nesse projeto](https://github.com/lpsm-dev/terraform-opsgenie-security-hub/issues).

<div align="center">

Dê uma ⭐️ para esse projeto se ele te ajudou!

<img alt="gif-footer" src="https://github.com/lpsm-dev/lpsm-dev/blob/main/.github/assets/yoda.gif" width="225"/>

<br>
<br>

Feito com 💜 por [mim](https://github.com/lpsm-dev) :wave: inspirado no [readme-md-generator](https://github.com/kefranabg/readme-md-generator)

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>
<!-- END_TF_DOCS -->
