# hypertrader2-crons

Scheduler-only companion to the private [HYPERTRADER2](https://github.com/NoBones1/HYPERTRADER2) repo.

This repo contains **only** GitHub Actions workflow files that fire on a cron
schedule and `curl` Vercel API endpoints in the HYPERTRADER2 deployment. It
contains zero strategy logic, zero data, and zero proprietary code. It exists
solely because GitHub Actions runs unlimited free on public repos, and the
Vercel Hobby plan caps internal crons at 2 — so by hosting the cron *triggers*
here and keeping the *logic* private, we get free scheduling without exposing
strategy parameters.

## Architecture

```
This repo (public)              HYPERTRADER2 (private)
─────────────────              ────────────────────────
.github/workflows/cron-*.yml    src/dashboard/  (Next.js)
       │                              │
       │ curl with                    │ deploys to
       │ Bearer CRON_SECRET           ▼
       └──────────────────────▶  Vercel deployment
                                      │
                                      ▼
                                 Supabase (signals table)
```

The workflows are dumb. They do exactly one thing: `curl` a URL, check for
HTTP 200, exit. All the signal computation happens on the Vercel side.

## What's exposed by this repo being public

- The 9 cron job names (oracle-dislocation, funding-acceleration, etc).
- Their cadences (every 10/15/30/60 min).

Nothing else. No thresholds, no parameters, no strategy logic, no schemas.

## Setup (when reviving the Vercel deploy)

All 9 workflows currently have `schedule:` commented out — they'll only fire
on manual `workflow_dispatch`. To activate them on a schedule:

1. Set the two required secrets on this repo:
   ```sh
   gh secret set VERCEL_DEPLOY_URL --repo NoBones1/hypertrader2-crons
   gh secret set CRON_SECRET --repo NoBones1/hypertrader2-crons
   ```
   The `CRON_SECRET` value must match the env var of the same name on the
   Vercel deployment.

2. Uncomment the `schedule:` block in each workflow file (one-line uncomment),
   commit, push.

3. Optionally trigger one manually first to validate the wiring:
   ```sh
   gh workflow run cron-signal-oracle-dislocation.yml \
     --repo NoBones1/hypertrader2-crons
   ```

## Why split-repo over alternatives

| Option | Free? | Strategy private? |
|---|---|---|
| Make HYPERTRADER2 public | yes | no |
| Path B on private repo | ~$174/month | yes |
| **Split repo (this)** | **yes** | **yes** |
| Local crontab from laptop | yes | yes, but laptop-bound |

See HYPERTRADER2 `.planning/quick/260503-vercel-first-deploy-and-cron-port/`
for the broader Vercel→GitHub Actions migration history.
