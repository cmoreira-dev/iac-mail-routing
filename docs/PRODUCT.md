# Product: iac-mail-routing

**What:** Reusable OpenTofu/Terraform module for inbound mail: Cloudflare Email Routing on a zone (MX and Cloudflare's SPF), destination addresses, one forwarding rule per address, and the catch-all. One submodule, `module/cloudflare-email-routing`, consumed with Terragrunt's `//<path>` source syntax. Email only: keep other permissions and resources out.

**For whom:** the platform owner, for the inbound addresses of the org's domains; applied by the live-infra repository.

**What good looks like:**
- every public address of a domain reaches one verified mailbox;
- anything not listed follows an explicit catch-all policy;
- product values never leak into the module.

**Out of scope:** outbound and transactional mail.
