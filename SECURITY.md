# Security

LeadRails handles HMAC signing keys, customer lead data, and integration credentials for downstream destinations. We take security seriously.

## Reporting a vulnerability

If you believe you've found a security vulnerability in any LeadRails repo or service:

- **Don't open a public issue.**
- Email [dev@austin.lowther.me](mailto:dev@austin.lowther.me) with the details, including reproduction steps where possible.
- Expect a response within 48 hours.

We'll work with you on disclosure timing and credit you (if you want) in the fix announcement.

## Scope

In scope:
- Any repo in the `leadrails` GitHub org.
- The `intake.leadrails.dev`, `admin.leadrails.dev`, `app.leadrails.dev`, and `leadrails.dev` surfaces.
- The `@leadrails/*` packages published to npm and JSR.

Out of scope:
- Vulnerabilities in third-party services we integrate with (Cloudflare, npm, JSR, etc.) — report those to the vendor directly.
- Issues that require physical access to a customer's device.
- Social engineering attacks against LeadRails staff.
- Denial-of-service via volumetric attacks (Cloudflare handles those).

## Hall of fame

When we get our first security report, this is where we'll thank them.
