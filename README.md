# clawbot-keepalive

Zero-secret 24/7 external healthcheck keep-alive for `https://weixin-clawbot-us.onrender.com/health`.

- `Keep Render Alive` (`*/5 * * * *`): probes `/health?src=gh_actions` every 5 minutes using unlimited public-repo GitHub Actions minutes.
- `Anti-Idle Heartbeat` (`0 0 1,15 * *`): refreshes `heartbeat.txt` twice a month so GitHub never auto-disables scheduled workflows after 60 days of repository inactivity.
