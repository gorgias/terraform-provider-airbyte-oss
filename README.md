# airbyte

<!-- Start SDK Installation -->
## SDK Installation

To install this provider, copy and paste this code into your Terraform configuration. Then, run `terraform init`.

```hcl
terraform {
  required_providers {
    airbyte = {
      source  = "aballiet/airbyte-oss"
      version = "1.1.1"
    }
  }
}

provider "airbyte" {
  # Must match your Airbyte server endpoint (airbyte-server-svc on k8s)
  server_url = "http://localhost:8001/api/"
  username   = "YOUR_USERNAME"
  password   = "YOUR_PASSWORD"
}
```
<!-- End SDK Installation -->

<!-- Start SDK Example Usage -->
### Testing the provider locally

Should you want to validate a change locally, the `--debug` flag allows you to execute the provider against a terraform instance locally.

This also allows for debuggers (e.g. delve) to be attached to the provider.

### Example

```sh
go run main.go --debug
# Copy the TF_REATTACH_PROVIDERS env var
# In a new terminal
cd examples/your-example
TF_REATTACH_PROVIDERS=... terraform init
TF_REATTACH_PROVIDERS=... terraform apply
```
<!-- End SDK Example Usage -->

<!-- Start SDK Available Operations -->

<!-- End SDK Available Operations -->

<!-- Placeholder for Future Speakeasy SDK Sections -->



Terraform allows you to use local provider builds by setting a `dev_overrides` block in a configuration file called `.terraformrc`. This block overrides all other configured installation methods.

Terraform searches for the `.terraformrc` file in your home directory and applies any configuration settings you set.

```
provider_installation {

  dev_overrides {
      "registry.terraform.io/airbyte/scaffolding" = "<PATH>"
  }

  # For all other providers, install them directly from their origin provider
  # registries as normal. If you omit this, Terraform will _only_ use
  # the dev_overrides block, and so no other providers will be available.
  direct {}
}
```

Your `<PATH>` may vary depending on how your Go environment variables are configured. Execute `go env GOBIN` to set it, then set the `<PATH>` to the value returned. If nothing is returned, set it to the default location, `$HOME/go/bin`.


<!-- Start Connector Version Caveats -->
## Known connector-version caveats

Connector versions pinned through this provider select the code Airbyte runs on each sync. A few source connector versions have public reports of silently omitted records in specific sync scenarios:

- `source-shopify` `3.5.1` / `4.0.0` - bulk streams (`discount_codes`, `metafield_customers`, `transactions`), incremental with `objectCount >= job_checkpoint_interval`: the connector cancels the bulk job, emits zero records and advances state (airbytehq/airbyte#85372).
- `source-hubspot` `6.13.0` - `deals`, full_refresh_overwrite with concurrent updates: public report of missing deals on a completed sync (airbytehq/airbyte#91051; fix documented in `6.14.2` on the no-state path).

Consider checking pinned versions at plan time and warning when one appears in a known-affected list. An open example of a per-version check with cited evidence per connector x stream x scenario x version is Drift Radar: https://apify.com/merry_backrest/drift-radar-airbyte-hubspot-deals-demo
<!-- End Connector Version Caveats -->
### Contributions

Feel free to open a PR or a Github issue as a proof of concept and I'll do my best to include it in a future release!

### SDK Created with the great help of [Speakeasy](https://www.speakeasyapi.dev/)
