# AV Flow — licence status

Live licence control for AV Flow deployments. Each deployment's app fetches `status.json`,
looks itself up by **licence ID**, and locks if suspended/revoked (fail-open if this file
can't be reached). This repo is **public on purpose** — it holds only opaque licence IDs
and statuses, never customer names or keys.

Each box's `.env` sets `LICENCE_STATUS_URL` to this file's raw URL:
`https://raw.githubusercontent.com/<owner>/avflow-status/main/status.json`

## status.json — keyed by licence ID
```json
{
  "AVF-3812": { "status": "active" },
  "AVF-0008": { "status": "suspended" },
  "AVF-0009": { "status": "revoked" },
  "AVF-0010": { "status": "active", "until": "2028-12-30" }
}
```
- `active` — licensed and running
- `suspended` — temporarily blocked (e.g. late payment); set back to `active` to restore
- `revoked` — permanently blocked
- `until` — optional: override the licence's own expiry (central renewal, no new key)

## To change a customer
Edit `status.json`, commit, push. The customer's app picks it up on its next check
(usually within a minute). Keep a private note mapping licence ID → customer; this file
stays opaque.
