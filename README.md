# 46th Gloucester Scout Group

Shared GitHub Actions for the group's repositories.

## Deploy to Cloudflare

Pin `46th-gloucester/.github/actions/deploy-cloudflare` to a reviewed full commit SHA from `main`. Update the pin by pull request in each application. Revert the pin to restore the previous action.

The application controls verification, deployment enablement, pushes to `main`, production environment access and deployment concurrency. Build the application and install Wrangler before calling the action.

The action needs `contents: read` and the application's `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` as step environment variables. It checks the current commit on `main` immediately before publishing and skips outdated runs.

Set `keep-vars: 'true'` to preserve Worker variables configured in the Cloudflare dashboard. By default the action uses Wrangler's standard deployment behaviour.
