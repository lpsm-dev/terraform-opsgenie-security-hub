# Contributing to terraform-opsgenie-security-hub

Keep the generated Terraform reference inside its existing markers. Explain IAM and state implications. Never attach a plan, credentials or webhook URLs to a PR.

## Local checks

Use Terraform or OpenTofu, and Python 3, yamllint, actionlint, Task v3, Lefthook v2 and Gitleaks v8.30 or newer. Review `lefthook.yml` before installing hooks. If you already manage Git hooks, check your existing setup first. Running `task check` manually does not require hook installation.

| Command | When to use it |
| --- | --- |
| `task hooks` | Install the repository hooks once per checkout |
| `task staged` | Before committing, check staged whitespace and scan the index for secrets |
| `task test` | Check formatting, workflow YAML and ignore rules for local plans and variable files. Provider validation is separate. |
| `task check` | Before pushing, check unstaged whitespace, staged changes and project tests |

The staged scan covers only the index. Review the full diff before opening a pull request.

## Review a routing change

From the root, use `tofu fmt -check -recursive src` or `terraform fmt -check -recursive src`. Success leaves the files untouched. Trace the changed [rule](src/aws_cloudwatch_rules.tf) through the [topic and subscription](src/aws_sns.tf). Compare a synthetic matching event with one that differs in a single field.

For example, change a new Inspector finding from `HIGH` to `LOW`. The Inspector rule should stop matching. Record only the test inputs and the expected route. A format check cannot confirm provider behavior or alert delivery.

## Pull requests

1. Branch from the latest main. Keep each change focused.
2. Use a Conventional Commit subject such as `docs: clarify local setup`.
3. Include the motivation, expected behavior, checks run and any untested paths. Use sanitized examples.
4. Request review before merging. English and Portuguese contributions are welcome.

## Security reports

Use the repository’s [private reporting page](https://github.com/lpsm-dev/terraform-opsgenie-security-hub/security/advisories/new) if enabled. Otherwise ask the maintainer for a private channel without posting sensitive details. If a credential was exposed, revoke it before sharing a redacted report.

[Guia em português](CONTRIBUTING.pt-BR.md)
