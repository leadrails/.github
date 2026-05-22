<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leadrails/.github/main/profile/lockup-horizontal-dark.svg">
    <img src="https://raw.githubusercontent.com/leadrails/.github/main/profile/lockup-horizontal.svg" width="320" alt="LeadRails" />
  </picture>
</p>

<p align="center">
  <strong>Your leads land where they should. Every time.</strong>
</p>

<p align="center">
  <a href="https://leadrails.dev/?ref=github">leadrails.dev</a>
</p>

---

## What we do

LeadRails connects your website's contact form to where your business actually works. Your CRM. Your phone. Your team's Slack. Your email.

Somebody fills out your form. We sign it, route it, retry if it fails, and tell you when something goes wrong. Five-minute setup. 1,000 leads a month, free forever.

## Who it's for

- Small business owners running a website that generates leads. Plumbers, real estate agents, contractors, attorneys. Anyone whose next job depends on the form working.
- Agencies managing lead routing for multiple clients without rebuilding the same Zapier in each client's account.

If you've ever lost a lead to a missed Slack ping, a Zap that failed silently, or an email that bounced, you're our audience.

## How we're different

| | Form-provider email | iPaaS (Zapier / Make / n8n) | LeadRails |
|---|---|---|---|
| **Reliability** | None | Opaque retries | Per-destination retries, alerts, audit trail |
| **Pricing** | Free, fragile | Per-step (compounds with destinations) | Per lead received |
| **Sender reputation** | Shared | Shared | Your own (BYO Postmark / Resend / Twilio) |
| **Setup time** | Zero | Hours | Five minutes |
| **Audit trail** | None | Limited | First-class, queryable |

## What's in this org

| Repo | What it is | Status |
|---|---|---|
| [`sdk`](https://github.com/leadrails/sdk) | Public JavaScript SDK. Drop into any Node, Bun, Deno, or Cloudflare Workers app to send signed lead events. | Coming soon |
| [`schema`](https://github.com/leadrails/schema) | Wire-contract schema. Published to JSR + npm as `@leadrails/schema`. | Coming soon |
| [`platform`](https://github.com/leadrails/platform) | Core service. Workers, admin UI, internal packages. | Private during alpha |

## Status

Pre-launch alpha. We're shipping fast and want your feedback.

- Open an issue on any public repo to flag a bug or request a feature.
- Email [dev@austin.lowther.me](mailto:dev@austin.lowther.me) to talk directly.

## License

Code in this org is MIT-licensed unless noted otherwise per repo.

---

<p align="center">
  Built by <a href="https://github.com/ALow-Dev">Austin Lowther</a>.
</p>
