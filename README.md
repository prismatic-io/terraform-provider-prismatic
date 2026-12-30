# Prismatic Terraform Provider

Use this Terraform and OpenTofu provider to manage [Prismatic](https://prismatic.io/docs/) resources, including integrations, custom connectors, organization users, and signing keys.

## Requirements

You need one of the following:

- [Terraform](https://developer.hashicorp.com/terraform/install) 1.0 or later
- [OpenTofu](https://opentofu.org/) 1.6 or later

The provider is published to the [Terraform Registry](https://registry.terraform.io/providers/prismatic-io/prismatic/latest) and the [OpenTofu Registry](https://search.opentofu.org/provider/prismatic-io/prismatic/latest).

## Quick start

1. Add the provider to your configuration. This example imports an integration from its YAML definition, which it reads from `integration.yaml` in the same directory:

   ```tf
   terraform {
     required_version = ">= 1.0"

     required_providers {
       prismatic = {
         source  = "prismatic-io/prismatic"
         version = "~> 0.5.1"
       }
     }
   }

   provider "prismatic" {}

   resource "prismatic_integration" "example" {
     definition = file("${path.module}/integration.yaml")
   }
   ```

2. Set your credentials. The provider connects to `https://app.prismatic.io` by default. If your tenant is in another [region](https://prismatic.io/docs/configure-prismatic/deployment-regions/) or a private cloud, export `PRISMATIC_URL` first. Then use the [Prism CLI](https://prismatic.io/docs/cli/) to log in and save a refresh token to the environment variable that the provider reads:

   ```sh
   prism login
   export PRISMATIC_REFRESH_TOKEN="$(prism me token --type refresh)"
   ```

   If your refresh token grants access to multiple tenants, also export `PRISMATIC_TENANT_ID`. Run `prism me` to find your tenant ID.

3. Initialize your working directory and apply the configuration. With OpenTofu, use `tofu` in place of `terraform`:

   ```sh
   terraform init
   terraform apply
   ```

## Documentation

- [Provider reference](https://registry.terraform.io/providers/prismatic-io/prismatic/latest/docs): provider configuration, resources, and data sources
- [Authentication in a CI/CD system](https://prismatic.io/docs/api/ci-cd-system/): get and revoke refresh tokens
- [Integrations](https://prismatic.io/docs/integrations/) and [custom connectors](https://prismatic.io/docs/custom-connectors/): build the integrations and connectors that you manage with this provider

To publish connectors and integrations from GitHub Actions without Terraform, use [component-publisher](https://github.com/prismatic-io/component-publisher) and [integration-publisher](https://github.com/prismatic-io/integration-publisher).

## Development

See [DEV.md](DEV.md) for tooling, tests, and compatibility checks.

## License

This repository is [MIT licensed](LICENSE).
