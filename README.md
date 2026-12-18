# terraform-cloudflare-lz-ai-gateway

One AI Gateway and its dynamic routes.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `ai_gateway` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "ai_gateway" {
  source  = "CloudflareLandingZone/lz-ai-gateway/cloudflare"
  version = "~> 1.0"

  account_id = "0123456789abcdef0123456789abcdef"
  gateway_id = "example-assistant"

  cache      = { ttl = 300 }
  rate_limit = { limit = 600, interval = 60, technique = "sliding" }
  retries    = { max_attempts = 2, delay_ms = 500, backoff = "exponential" }

  # A placeholder profile UUID, so the DLP policy mapping is planned.
  dlp_policies = {
    block-card-numbers = {
      action   = "BLOCK"
      check    = ["REQUEST", "RESPONSE"]
      profiles = ["00000000-0000-4000-8000-000000000000"]
    }
  }

  guardrails = {
    prompt   = { prompt_injection = "BLOCK", hate = "FLAG" }
    response = { hate = "FLAG" }
  }

  # A metadata partition and a filter, so both metadata modes are planned.
  spend_limits = {
    per_user = {
      limit        = 5
      window       = 86400
      partition_by = ["user_id"]
    }
    premium_models = {
      limit            = 200
      window           = 86400
      technique        = "fixed"
      providers        = ["openai"]
      metadata_filters = { team = ["research"] }
    }
  }

  # Every element type the module supports, so the graph checks and the
  # output and property mapping all have something to walk.
  routes = {
    support-default = {
      elements = {
        start = { type = "start", outputs = { next = "plan_check" } }
        plan_check = {
          type       = "conditional"
          conditions = jsonencode({ "metadata.plan" = { "$eq" = "free" } })
          outputs    = { true = "per_user_cap", false = "primary" }
        }
        per_user_cap = {
          type       = "rate"
          key        = "metadata.user_id"
          limit      = 100
          limit_type = "count"
          window     = 3600
          outputs    = { success = "primary", fallback = "budget" }
        }
        primary = {
          type     = "model"
          provider = "openai"
          model    = "gpt-5-mini"
          retries  = 1
          timeout  = 30000
          outputs  = { success = "end", fallback = "budget" }
        }
        budget = {
          type     = "model"
          provider = "workers-ai"
          model    = "@cf/meta/llama-3.1-8b-instruct"
          retries  = 0
          timeout  = 30000
          outputs  = { success = "end" }
        }
        end = { type = "end" }
      }
    }
  }
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.20` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
