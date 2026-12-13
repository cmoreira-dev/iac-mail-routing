# iac-mail-routing

Reusable Terraform module: Cloudflare Email Routing (inbound mail) and the
inbound DNS records it needs on the zone. Not tied to any one product — every
domain, address and identifier is passed in via `inputs` from the Terragrunt
unit that consumes it.

One submodule, consumed via Terragrunt's `//<path>` source syntax:

| Submodule | Provider | Owns |
|---|---|---|
| `module/cloudflare-email-routing` | Cloudflare | MX + Cloudflare's own SPF on the root domain, destination addresses, per-address rules, catch-all |

Outbound mail is out of scope. The former Amazon SES submodules
(`aws-ses-domain`, `aws-ses-smtp-user`) and the SES-specific outbound DNS
submodule (`cloudflare-mail-dns`) were removed once their only consumer moved
transactional mail to another provider. Pin to an older ref if you still need
them, but they are no longer maintained.

`tofu validate` passes on the module.

### `cloudflare-email-routing`

Given `domain_name` (the zone is looked up from it — never pass a raw zone
ID), `addresses` (local-part -> a single destination mailbox) and a
catch-all policy:

- `cloudflare_email_routing_dns` enables Email Routing on the zone — this is
  the resource that makes Cloudflare add the MX + its own SPF include, no
  `cloudflare_dns_record` needed for that part.
- One `cloudflare_email_routing_address` per distinct destination mailbox
  (deduped across `addresses` and the catch-all destination, if forwarding).
- One `cloudflare_email_routing_rule` per entry in `addresses`, matching the
  full `local-part@domain` and forwarding to its destination.
- One `cloudflare_email_routing_catch_all` for anything not explicitly
  listed — `drop` or `forward`, via `catch_all_action`.

**Cloudflare does not support forwarding one address to more than one
destination.** A forward action with more than one value is rejected
("forward action must contain exactly one destination"), and so is a second
rule matching the same address ("Duplicated Zone rule") — confirmed live
against the real API, not just the docs. If several people need the same
mail, route it to one mailbox and forward/distribute from there.

**Manual step Terraform cannot do:** Cloudflare emails every new destination
address a confirmation link. Until that's clicked, the address (and any rule
pointing at it) stays `unverified` and mail is not actually delivered. Check
the `address_verification_status` output after apply.

## Usage

Consumed via Terragrunt from `<live-infra-repo>`, pointing `source` at the
submodule path:

```hcl
# <live-infra-repo>/cloudflare/email-routing/terragrunt.hcl (example)
include "root" {
  path = find_in_parent_folders("root.hcl")
}

include "account" {
  path = find_in_parent_folders("account.hcl")
}

terraform {
  source = "git::https://github.com/cmoreira-dev/iac-mail-routing.git//module/cloudflare-email-routing?ref=v0.1.0"
}

inputs = {
  domain_name = "example.com"
  addresses = {
    contato = "you@gmail.com"
  }
}
```

Product-specific values (domain, addresses) belong in that unit's `inputs`,
never in this module.

## Releases

Consumers pin a semver tag (`?ref=vX.Y.Z`), never `main`: an unpinned ref
rolls out on whatever run of the consumer comes next, without a plan of its
own.

1. Merge the change to `main` through a PR.
2. Tag the merge commit and push the tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.
   Use semver: patch for fixes and docs, minor for new inputs or resources,
   major for breaking input changes or destroys.
3. Renovate (terragrunt manager, `github-tags` datasource) opens the bump PR
   in live-infra. It only detects tag refs, not branches or commit SHAs.
   Merging that PR runs the apply, so read its plan first.

## Requirements

- OpenTofu/Terraform `>= 1.10.0`
- `cloudflare/cloudflare` `~> 5.0` — v5 renamed several resources relative to
  v4; follow the v5 docs when changing the module.

## Pending

- [x] Release tag convention: `vX.Y.Z` (see [Releases](#releases)).
