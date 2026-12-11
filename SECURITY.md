# Security policy

## Reporting a vulnerability

Please do not open a public issue for a security problem. Use GitHub's private vulnerability reporting: open the repository's **Security** tab and choose **Report a vulnerability**. Include what you found, how to reproduce it, and the impact.

You can expect a reply within a week. Fixes land on `main`, and the report is credited unless you prefer otherwise.

## What to know

- The EIA API key is read only on the server, in `src/lib/eia/client.ts`. The browser only calls this site's own `/api` routes. Never expose a key with a `NEXT_PUBLIC_` prefix.
- The app stores only the theme choice in `localStorage`. It has no accounts and no database.
- Please never include real API keys in an issue or pull request. If a key leaks, request a new one from the EIA.
