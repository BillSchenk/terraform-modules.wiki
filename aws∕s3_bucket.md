# Usage

## Usage in Terragrunt

To use this module in your Terragrunt deploy, refer to the below example:
```hcl
terraform {
  source = "git@github.com:BillSchenk/terraform-modules.git?ref=aws/s3_bucket/v1.1.1"
}
```

## Usage in Terraform

```hcl
module "aws_s3_bucket" {
  source = "git@github.com:BillSchenk/terraform-modules.git?ref=aws/s3_bucket/v1.1.1"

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
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_s3_bucket.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket) | resource |
| [aws_s3_bucket_lifecycle_configuration.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_lifecycle_configuration) | resource |
| [aws_s3_bucket_public_access_block.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_public_access_block) | resource |
| [aws_s3_bucket_server_side_encryption_configuration.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_server_side_encryption_configuration) | resource |
| [aws_s3_bucket_versioning.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_versioning) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_bucket_name"></a> [bucket\_name](#input\_bucket\_name) | Name of the S3 bucket | `string` | n/a | yes |
| <a name="input_block_public_access"></a> [block\_public\_access](#input\_block\_public\_access) | Block all public access to the S3 bucket | `bool` | `true` | no |
| <a name="input_encryption_algorithm"></a> [encryption\_algorithm](#input\_encryption\_algorithm) | Server-side encryption algorithm to use | `string` | `"AES256"` | no |
| <a name="input_encryption_enabled"></a> [encryption\_enabled](#input\_encryption\_enabled) | Enable server-side encryption for the S3 bucket | `bool` | `true` | no |
| <a name="input_lifecycle_rules"></a> [lifecycle\_rules](#input\_lifecycle\_rules) | List of lifecycle rules for the S3 bucket | <pre>list(object({<br/>    id                                 = string<br/>    status                             = string<br/>    expiration_days                    = optional(number)<br/>    noncurrent_version_expiration_days = optional(number)<br/>  }))</pre> | `null` | no |
| <a name="input_module_version"></a> [module\_version](#input\_module\_version) | Version of the module | `string` | `"1.1.1"` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | A map of tags to assign to the S3 bucket | `map(string)` | `{}` | no |
| <a name="input_versioning_enabled"></a> [versioning\_enabled](#input\_versioning\_enabled) | Enable versioning for the S3 bucket | `bool` | `false` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bucket_arn"></a> [bucket\_arn](#output\_bucket\_arn) | The ARN of the S3 bucket |
| <a name="output_bucket_domain_name"></a> [bucket\_domain\_name](#output\_bucket\_domain\_name) | The bucket domain name |
| <a name="output_bucket_hosted_zone_id"></a> [bucket\_hosted\_zone\_id](#output\_bucket\_hosted\_zone\_id) | The Route 53 Hosted Zone ID for this bucket's region |
| <a name="output_bucket_id"></a> [bucket\_id](#output\_bucket\_id) | The ID of the S3 bucket |
| <a name="output_bucket_region"></a> [bucket\_region](#output\_bucket\_region) | The AWS region this bucket resides in |
| <a name="output_bucket_regional_domain_name"></a> [bucket\_regional\_domain\_name](#output\_bucket\_regional\_domain\_name) | The bucket region-specific domain name |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.1` (2025-12-19)

- :twisted_rightwards_arrows:**[PR #11](https://github.com/BillSchenk/terraform-modules/pull/11)** - Update module_version default to 1.1.1

## `v1.1.0` (2025-10-24)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/BillSchenk/terraform-modules/pull/9)** - null 1.0.1
- feat: minor releases for both modules

## `v1.0.3` (2025-10-24)

- :twisted_rightwards_arrows:**[PR #7](https://github.com/BillSchenk/terraform-modules/pull/7)** - aws v1.0.3
- update aws module to 1.0.3

## `v1.0.2` (2025-10-24)

- :twisted_rightwards_arrows:**[PR #6](https://github.com/BillSchenk/terraform-modules/pull/6)** - aws v1.0.1
- update aws module 1.02

## `v1.0.1` (2025-10-23)

- :twisted_rightwards_arrows:**[PR #2](https://github.com/BillSchenk/terraform-modules/pull/2)** - add changes

## `v1.0.0` (2025-10-23)

- :twisted_rightwards_arrows:**[PR #1](https://github.com/BillSchenk/terraform-modules/pull/1)** - initial modules