# timepool-webcal
Webcal access for timepool

## Settings

| Variable | Meaning |
| --- | --- |
| `TIMECARE_USERNAME`, `TIMECARE_PASSWORD` | Login for TimeCare Pool |
| `CALENDAR_TOKEN` | Random token in the feed URL, at least 32 characters. Create one with `openssl rand -hex 32`. Without it the token is derived from the login, which lets anyone who sees the URL test password guesses offline. |
| `CRON_SCHEDULE` | When to read the schedule, default `0 6 * * *` |

The feed is at `/calendar/<token>.ics`. The token is written to `calendar_token.txt` in the container, not to the log.
