# Tech debt

Known debt, with why it matters and the proposed way out. Closing an item = the PR that fixes it removes it here.

## The SES submodules have no consumer (2026-11-29)

`module/aws-ses-domain` and `module/aws-ses-smtp-user` are no longer used: the only consumer moved transactional mail
to another provider and destroyed everything these modules created. They still ship, so a new consumer could pick them
up without knowing they are unmaintained.

**Way out:** remove both submodules in a release with a new major tag (they are a breaking change for anyone pinned to
them), and reduce this module's scope to Cloudflare Email Routing and inbound DNS.
