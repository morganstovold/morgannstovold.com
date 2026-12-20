# morgannstovold.com

> **Archived (December 2026).** This site has been replaced by a new portfolio in a separate project, which takes over morgannstovold.com. Every Alchemy stage here has been destroyed, the CI stack's secrets and Cloudflare token are gone, and GitHub Actions is turned off for this repo. The code stays as a record and no longer deploys.

Personal site and freelance portfolio. [Astro](https://astro.build) on [Cloudflare Workers](https://developers.cloudflare.com/workers/), deployed with [Alchemy](https://alchemy.run).

Pages are prerendered to static HTML. Two parts render on request as [server islands](https://docs.astro.build/en/guides/server-islands/):

- **GitHub activity** (`src/components/ActivityFeed.astro`): contribution calendar and recent repos from GitHub's GraphQL API, cached for an hour per Cloudflare location.
- **Contact form** (`src/components/ContactForm.astro`): an Astro Action that checks [Turnstile](https://developers.cloudflare.com/turnstile/) and sends mail through [Resend](https://resend.com). `/contact` renders the same form without JavaScript.

Copy lives in `src/site.ts` (projects, services, timeline, links).

## Develop

```bash
bun install
bun run dev            # http://localhost:1337
```

Outside `prod`, Turnstile uses Cloudflare's always-pass test keys and email sending is disabled. The activity section uses your Alchemy profile's GitHub login when it has one (`alchemy profile edit --add GitHub`, method `gh-cli`), and otherwise shows a link to the GitHub profile.

```bash
bun run check          # astro check + oxlint + oxfmt
bun run images         # shrink oversized images in src/
```

## Deploy (retired)

Pushes to `master` used to deploy to production and pull requests got preview stages (`.github/workflows/deploy.yml`). The workflow is disabled, Actions is off for the repo, and the secrets and variables it read have been deleted, so nothing runs on push.

To deploy again you would need to: turn Actions back on, enable the workflow, and recreate the CI secrets and variables with the one-time CI stack. Don't do this while the new site is serving morgannstovold.com, or the two projects will compete for the domain. The CI stack mints a scoped Cloudflare API token and copies `GH_ACTIVITY_TOKEN` from the profile's GitHub login, so `.env` only needs `RESEND_API_KEY`, `CONTACT_FROM_EMAIL`, and `CONTACT_TO_EMAIL`:

```bash
bun alchemy deploy --config stacks/github.ts --profile admin
```
