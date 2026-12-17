# Market Brief — Docker deployment (e.g. for a Raspberry Pi)

Runs the same logic as `.github/workflows/push-market-brief.yml`, but as a
long-running Docker container with its own cron schedule — no dependency on
GitHub Actions at all. This also sidesteps GitHub's "scheduled workflows
auto-disable after 60 days of repo inactivity" behavior, since this runs
entirely on your own hardware.

## Why you'd use this instead of GitHub Actions

- Keeps running even if this repo goes quiet for months
- No GitHub account/billing dependency for the automation itself
- Cron runs in the container's local timezone (`America/New_York`, with
  real Daylight Saving handling), instead of GitHub Actions' fixed-UTC cron
  that drifts by an hour twice a year

## Files

- `push-market-brief.sh` — standalone version of the workflow's bash/Python logic (no GitHub-specific bits)
- `Dockerfile` — Alpine-based image with bash, curl, jq, python3, and cron
- `crontab` — runs the script 3x/weekday: 9:45am, 12:30pm, 4:30pm ET
- `entrypoint.sh` — works around a Docker+cron gotcha (see below)
- `docker-compose.yml` — the easiest way to build and run it
- `deploy.sh` — one-shot script that checks prerequisites, sets up `.env` interactively, builds, starts, and offers an immediate test run
- `.env.example` — copy to `.env` and fill in your real webhook URL (or let `deploy.sh` create it for you)

> **If you copy these files from a Windows machine** (including via WinSCP's
> "text" transfer mode, or a `git clone` with `core.autocrlf=true`), the
> shell scripts can pick up CRLF line endings, which breaks their
> `#!/usr/bin/env bash` shebang with an error like `bash\r: No such file or
> directory`. Fix on the target machine with:
> `sed -i 's/\r$//' deploy.sh push-market-brief.sh entrypoint.sh crontab`

## Deploy on your Pi

These commands run **on the Pi itself** (over SSH) — I can't reach a
private/local IP like `10.x.x.x` from this session, so this part is on you.

### Easiest: `deploy.sh`

```bash
# 1. Get these files onto the Pi, e.g.:
scp -r market-brief/docker/ pi@10.242.1.43:~/market-brief-docker

# 2. SSH in and run the deploy script
ssh pi@10.242.1.43
cd ~/market-brief-docker
./deploy.sh
```

It will: check Docker is installed and running, prompt you for your TRMNL
webhook URL if `.env` doesn't exist yet, build and start the container,
show its status, and offer to run the script once immediately so you don't
have to wait for the next scheduled time to see if it worked.

### Manual equivalent, if you'd rather run each step yourself

```bash
cp .env.example .env
nano .env   # paste your real MARKET_BRIEF_WEBHOOK_URL
docker compose up -d --build
docker compose ps
docker compose logs -f
```

The container stays running (via `crond -f`) and fires the script on
schedule; `restart: unless-stopped` means it survives a Pi reboot.

### Test it immediately instead of waiting for the next scheduled time

```bash
docker compose exec market-brief sh -c '. /app/env.sh; /app/push-market-brief.sh'
```

### Updating after a template/script change

```bash
# back on the Pi, after re-copying the updated files:
./deploy.sh
# (or: docker compose up -d --build)
```

## The Docker+cron environment-variable gotcha

Docker environment variables (from `-e` or `environment:` in compose) are
only set for PID 1 in the container. Busybox's `crond` runs each job in a
near-empty environment, so a cron job can't see `MARKET_BRIEF_WEBHOOK_URL`
just because it was passed to `docker run`. `entrypoint.sh` works around
this by dumping that one variable to `/app/env.sh` at container startup,
which the crontab sources (`. /app/env.sh;`) before running the script each
time. If you add more env vars the script needs, add them to the `grep -E`
pattern in `entrypoint.sh` too.

## Optional: show this device's battery/wifi in the header

TRMNL doesn't have a platform-wide status bar that works across every
plugin — but you can bake this specific device's real battery % and wifi
signal into Market Brief's own header, so it shows up every time this
screen refreshes.

To enable it, add to your `.env` (or re-run `./deploy.sh` against a fresh
`.env` and it'll prompt you for these):

```
TRMNL_ACCOUNT_API_KEY=trmnl_xxxxxxxxxxxxxxxx
# Only needed if your account has more than one TRMNL device:
DEVICE_FRIENDLY_ID=XXXXXX
```

Get the account API key from **trmnl.com → Account → Developer → "New
account API key"** (NOT the per-device "Device API Key" — that's for a
different purpose). `DEVICE_FRIENDLY_ID` is optional and only needed to
pick a specific device if your account has more than one; find it under
that device's own settings page on trmnl.com.

This is purely additive: if these aren't set, the script behaves exactly
as before — the header simply doesn't show a battery/wifi line, no errors.
After changing `.env`, apply it with:

```bash
docker compose up -d --build
docker compose exec market-brief sh -c '. /app/env.sh; /app/push-market-brief.sh'
```

## Status: verified working on a Raspberry Pi

This has been deployed and tested end-to-end on a real Raspberry Pi: built
successfully, started cleanly (after fixing an initial `crond`-as-PID-1
crash loop — see `docker-compose.yml`'s `init: true`), and a manual test
run successfully fetched live quotes, trending tickers, and headlines, then
pushed to TRMNL with HTTP 200. The scheduled cron times have not yet fired
on their own (that just needs time to pass), but the script itself is
confirmed working in this environment.

## Running both GitHub Actions and this Docker setup at once?

Both would POST to the same TRMNL webhook independently. That's harmless —
TRMNL just takes whatever the most recent POST was — but means two systems
making near-duplicate requests on overlapping schedules. If you move to
this Docker setup, consider disabling the GitHub Actions workflow (Actions
tab → the workflow → "..." → Disable workflow) to avoid the redundancy.
