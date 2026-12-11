# blitziq-keepalive

Keeps the BlitzIQ production stack warm. Render's **Free** web service sleeps
after 15 minutes without inbound traffic; the scheduled workflow in this repo
pings it every 5 minutes so the first real visitor does not wait ~50 seconds
for a cold start.

## Targets

| Target | URL |
|---|---|
| API health | https://blitziq-api-is70.onrender.com/api/health |
| Public site | https://blitziq.in |

## Workflows

- `.github/workflows/keepalive.yml` — every 5 minutes. `curl --fail` with
  retries; the 90s timeout covers a cold start. Also runnable manually from the
  Actions tab.
- `.github/workflows/heartbeat.yml` — weekly commit to `heartbeat.txt`. GitHub
  disables scheduled workflows after 60 days without repository activity; the
  weekly commit prevents that.

## Notes

- The API URL is hardcoded in `keepalive.yml`. If the Render service moves,
  update it there (or set the `API_HEALTH_URL` repository variable override).
- GitHub cron can run late under load. For production, also add a free external
  monitor (UptimeRobot, cron-job.org) on the same `/api/health` URL.
- No secrets are stored here. The site and health endpoint are public.
