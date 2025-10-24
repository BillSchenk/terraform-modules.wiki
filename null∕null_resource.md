# Usage

## Usage in Terragrunt

To use this module in your Terragrunt deploy, refer to the below example:
```hcl
terraform {
  source = "git@github.com:BillSchenk/terraform-modules.git?ref=null/null_resource/v1.1.0"
}
```

## Usage in Terraform

```hcl
module "null_null_resource" {
  source = "git@github.com:BillSchenk/terraform-modules.git?ref=null/null_resource/v1.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_null"></a> [null](#provider\_null) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [null_resource.this](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_connection_host"></a> [connection\_host](#input\_connection\_host) | Host for remote connection | `string` | `null` | no |
| <a name="input_connection_password"></a> [connection\_password](#input\_connection\_password) | Password for remote connection | `string` | `null` | no |
| <a name="input_connection_port"></a> [connection\_port](#input\_connection\_port) | Port for remote connection | `number` | `22` | no |
| <a name="input_connection_private_key"></a> [connection\_private\_key](#input\_connection\_private\_key) | Private key for SSH connection | `string` | `null` | no |
| <a name="input_connection_timeout"></a> [connection\_timeout](#input\_connection\_timeout) | Timeout for remote connection | `string` | `"5m"` | no |
| <a name="input_connection_type"></a> [connection\_type](#input\_connection\_type) | Type of connection for remote-exec provisioner | `string` | `"ssh"` | no |
| <a name="input_connection_user"></a> [connection\_user](#input\_connection\_user) | User for remote connection | `string` | `null` | no |
| <a name="input_create"></a> [create](#input\_create) | Whether to create the null resource | `bool` | `true` | no |
| <a name="input_environment_variables"></a> [environment\_variables](#input\_environment\_variables) | Environment variables for the local-exec provisioner | `map(string)` | `{}` | no |
| <a name="input_local_exec_command"></a> [local\_exec\_command](#input\_local\_exec\_command) | Command to execute locally | `string` | `"echo 'No command specified'"` | no |
| <a name="input_local_exec_when"></a> [local\_exec\_when](#input\_local\_exec\_when) | When to run the local-exec provisioner | `string` | `"create"` | no |
| <a name="input_module_version"></a> [module\_version](#input\_module\_version) | Version of the module to echo | `string` | `"1.1.0"` | no |
| <a name="input_remote_exec_commands"></a> [remote\_exec\_commands](#input\_remote\_exec\_commands) | List of commands to execute remotely | `list(string)` | `null` | no |
| <a name="input_triggers"></a> [triggers](#input\_triggers) | A map of arbitrary strings that, when changed, will trigger the recreation of the resource | `map(string)` | `{}` | no |
| <a name="input_working_dir"></a> [working\_dir](#input\_working\_dir) | Working directory for the local-exec provisioner | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_id"></a> [id](#output\_id) | The ID of the null resource |
| <a name="output_module_version"></a> [module\_version](#output\_module\_version) | The module version that was echoed |
| <a name="output_triggers"></a> [triggers](#output\_triggers) | The triggers used for the null resource |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2025-10-24)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/BillSchenk/terraform-modules/pull/9)** - null 1.0.1
- feat: minor releases for both modules

## `v1.0.1` (2025-10-24)

- :twisted_rightwards_arrows:**[PR #8](https://github.com/BillSchenk/terraform-modules/pull/8)** - null 1.0.1
- update null module to 1.0.1

## `v1.0.0` (2025-10-24)

- :twisted_rightwards_arrows:**[PR #3](https://github.com/BillSchenk/terraform-modules/pull/3)** - fix null resource