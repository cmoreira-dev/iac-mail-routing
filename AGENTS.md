# iac-mail-routing: Cloudflare Email Routing (inbound mail)

Reusable OpenTofu/Terraform module for inbound mail: Cloudflare Email Routing on a zone (MX and Cloudflare's SPF), destination addresses, one forwarding rule per address, and the catch-all. One submodule, `module/cloudflare-email-routing`, consumed with Terragrunt's `//<path>` source syntax. Email only: keep other permissions and resources out.

This repo is PUBLIC: no IPs, hostnames, domains, account or client ids, node names, secret paths or private repo
names in code, docs or commits. Environment values live in the consumer's Terragrunt inputs, never here.

## Map

| Path | What |
|---|---|
| `module/cloudflare-email-routing/` | the module (inputs in `variables.tf`) |
| `docs/` | module docs (Backstage TechDocs, `mkdocs.yml`), product, decisions, log |
| `.github/workflows/ci.yml` | the gates below on every pull request |
| `renovate.json` | provider bumps |

Providers: `cloudflare/cloudflare` `~> 5.0` (v5 renamed resources: follow the v5 docs); OpenTofu `>= 1.10.0`.

## Gates

```bash
tofu fmt -check -recursive
(cd module/cloudflare-email-routing && tofu init -backend=false -input=false && tofu validate)
```

CI runs the same in `.github/workflows/ci.yml`. Do not commit `.terraform/`; a `.terraform.lock.hcl` changed only
by a local `init` is not part of the change.

## Conventions

- Consumers pin a semver tag (`?ref=vX.Y.Z`), never `main`. Release: merge to `main` through a pull request, then tag
  the merge commit (`git tag vX.Y.Z && git push origin vX.Y.Z`): patch for fixes and docs, minor for new inputs or
  resources, major for breaking input changes or anything that destroys. Renovate opens the bump in the consumer,
  and merging that bump applies it, so its plan is the real review.
- Every input documented in [docs/index.md](docs/index.md) when it is added or changed.
- Code, comments, docs and commit messages in English.

## Guardrails

- Every domain, address and identifier comes in through inputs; never hard-code product values or a raw zone id (the zone is looked up from `domain_name`).
- Cloudflare forwards one address to exactly one destination; a second rule on the same address is rejected.
- New destination addresses stay `unverified` until the confirmation e-mail is clicked: check the `address_verification_status` output after an apply.
- Outbound mail is out of scope (the former SES submodules were removed).
- Paths in `.agents/protected-paths.txt` need a human sign-off: the module itself (a consumer applies it), CI and
  the agent files. `agent-guard` fails on them and ai-review sends the pull request to a human.

## Docs and memory

- [docs/index.md](docs/index.md): inputs, rules, adoption. [docs/PRODUCT.md](docs/PRODUCT.md): what it is for.
- [docs/adr/](docs/adr/): decisions. [docs/LOG.md](docs/LOG.md): what shipped and how it was checked.
- [specs/](specs/README.md) for features; [evals/](evals/README.md).
- Skills: `.agents/skills/` (`write-spec`, `start-task`, `finish-task`).
