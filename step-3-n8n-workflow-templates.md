# Step 3: n8n Workflow Templates (v1)

## 1) knowledge_connect_request

- Trigger: Slack slash command or button (`Connect Google Drive`)
- Actions:
  1. Resolve `guest_id` from channel/user mapping.
  2. `POST /oauth/google/start`.
  3. Send DM or channel reply with auth URL.

Minimal payload to API:

```json
{
  "guest_id": "bob",
  "slack_user_id": "U1234567890",
  "redirect_hint": "slack"
}
```

## 2) knowledge_sync_scheduler

- Trigger: Cron (e.g. every 30 min)
- Actions:
  1. Fetch active connections from DB/API.
  2. Loop and `POST /knowledge/sync/run` per `connection_id`.
  3. Write status summary to operator channel.

## 3) knowledge_sync_failure_alert

- Trigger: webhook/event from connector on sync error
- Actions:
  1. Classify severity (`auth_expired`, `rate_limit`, `provider_down`).
  2. Notify `#operator-alert`.
  3. If `auth_expired`, send reconnect link via `knowledge_connect_request` flow.

## 4) knowledge_disconnect_flow

- Trigger: user command (`disconnect drive`)
- Actions:
  1. Confirm ownership (`guest_id` and Slack user).
  2. `POST /knowledge/disconnect`.
  3. Optional purge by policy.
  4. Notify user + operator.

## Recommended Variables

- `KNOWLEDGE_API_BASE_URL`
- `KNOWLEDGE_API_TOKEN`
- `SLACK_OPERATOR_ALERT_CHANNEL`
- `SYNC_DEFAULT_TOP_K`

## Guardrails

- Always pass `guest_id` to connector APIs.
- Never call search without tenant/user context.
- Log `request_id` through every workflow branch.
