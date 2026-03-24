# feishu-agent

Minimal Vercel middleware for a Feishu/OpenClaw CRM workflow.

## What this project is

- `api/crm.ts` exposes a single `POST /api/crm` endpoint.
- The endpoint accepts `feishu_user_id + action + payload`.
- In production mode it tries `user_access_token` first, then falls back to `tenant_access_token`.
- In mock mode it serves one in-memory CRM record so you can wire OpenClaw first and replace Feishu details later.

## Request example

```json
{
  "feishu_user_id": "ou_1234567890",
  "workflow": "crm",
  "action": "query_customer",
  "payload": {
    "customer_name": "张三"
  },
  "context": {
    "chat_id": "oc_abcdefg",
    "chat_type": "group",
    "raw_text": "@bot 查一下客户张三最近的状态"
  }
}
```

## Response shape

```json
{
  "ok": true,
  "action": "query_customer",
  "data": {
    "record_id": "rec_mock_001",
    "customer_id": "cust_001",
    "customer_name": "张三",
    "status": "跟进中",
    "owner": "李四",
    "last_follow_up": "2026-03-20",
    "next_step_suggestion": "本周内约一次线上沟通"
  },
  "error": null
}
```

## Local setup

1. Copy `.env.example` to `.env`.
2. Keep `CRM_USE_MOCK=true` for the first OpenClaw wiring pass.
3. Run `npm install`.
4. Run `npm run typecheck`.
5. Deploy to Vercel and point your OpenClaw HTTP skill at `/api/crm`.

## Production wiring

- Configure `USER_TOKEN_STORE_URL` if you already have a place to read `user_access_token` by `feishu_user_id`.
- Or skip that for now and rely on `FEISHU_APP_ID + FEISHU_APP_SECRET` to fetch `tenant_access_token`.
- Fill the Bitable env vars and map the CRM column names through the `FEISHU_CRM_FIELD_*` variables.

## OpenClaw example

- Example OpenClaw config: `examples/openclaw/openclaw.crm-agent.json5`
- Example skill: `examples/openclaw/skills/crm-service/SKILL.md`
- Helper script used by the skill: `examples/openclaw/skills/crm-service/scripts/call-crm.mjs`

This example uses an OpenClaw skill plus the built-in `exec` tool to call your Vercel endpoint. It avoids writing an OpenClaw plugin on day 1.

## Notes

- `query_customer` uses a simple exact-or-contains match after listing records. That is acceptable for MVP, but you should replace it with indexed search or view filters once the table grows.
- `update_customer_status` resolves the customer by `customer_id`, then updates the mapped status column.
- `create_customer` only maps `customer_name`, optional `customer_id`, and optional `status`. Extend the field map when your CRM schema stabilizes.
