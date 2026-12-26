# Seed MCP connection

## Configure in the client

Use the existing Seed MCP entry in the user's client. To connect the hosted
service for the first time, the user selects Streamable HTTP and enters the
MCP endpoint supplied by their operator. Use `seed-mcp` for a new connection.
Preserve existing entries and obtain approval before changing their settings.
Where supported, set the client tool timeout to 660 seconds for the default
600-second server deadline.

The user supplies any required credentials through the client's protected or
environment-backed header settings.

| Header | Purpose |
| --- | --- |
| `X-MCP-Billing-Mode` | `modelark` (Platform, default) or `agent_plan` |
| `X-ModelArk-Api-Key` | The key for the selected mode. Platform also covers Seed Audio 1.5 and managed Files. |
| `X-Seed-Speech-Api-Key` | Seed Audio 1.0 and Seed TTS |
| `X-MCP-Client-Secret` | Optional per-client admission separation |

Keep header values outside chat and model-visible tool arguments. Use the
configured connection and let the client apply its own credential settings.
Task and file access follow provider authorization. The optional client secret
affects admission only. Local stdio connections use server-side configuration.
Platform image and video requests, including previews, require the matching
private endpoint header on HTTP. Check [Platform setup](https://byteplus-sa.github.io/seed-mcp-docs/setup/install/)
for model-specific headers. Omit all of them on Agent Plan.

## Check availability without generating media

Use the client's tool list, then call `ark_list_models` with `{"input":{}}`.
Ordinary discovery requires no provider key, makes no provider calls and
returns `connection=null`. Check `models` and `services`. Look for Seed Audio
under `services` on Platform. A model appearing in discovery describes configured
capabilities. Provider authentication and entitlement are checked separately.

For hosted image/video configuration checks, use
`{"input":{"check_connection":true}}`. Omit `kind` to check both. This reports
header presence and route configuration. It makes no provider calls and covers
neither Seed Speech credentials nor local stdio. Share only the resulting
configuration status and fix missing settings in the client.

For a hosted Platform video, check `connection.routes` for the requested
public `model_id` with `configured=true` and `source="request_header"`.
`configuration_valid=true` may cover only the 2.5 routes. If the selected
2.6 route is missing, report the [required header name](../SKILL.md#seedance-26-and-26-flash)
and keep its value private. Even a dry run requires the matching header.
Never substitute another endpoint or billing mode.

On hosted image and video requests, omit `model` to use the service's default
route, or set the exact discovered public model ID the user requested. Use
discovered limits for duration, resolution, input media and supported modes.

## Agent Plan

Check the live schemas for `billing_mode` before configuring this optional
route. A server without it cannot be enabled by swapping an API key.

For [hosted Personal Agent Plan setup](https://byteplus-sa.github.io/seed-mcp-docs/setup/remote-agent-plan/),
use the same trusted `/mcp` endpoint. The operator receives the key in memory
for forwarding to the dedicated Plan API. Configure the connection once.

1. Set `X-MCP-Billing-Mode=agent_plan` and map the subscription key from the
   [Agent Plan console](https://ai.byteplus.com/ark/region:ap-southeast-1/subscription/agent-plan)
   privately to `X-ModelArk-Api-Key`. Never substitute a Platform or Coding Plan key.
2. Omit `X-MCP-Client-Secret` unless separate admission is needed. If supplied,
   use an independent secret of 32 random bytes encoded as 64 lowercase hex.
   Never send an empty value or reuse a provider key.
3. Verify with `ark_list_models` and `{"input":{"check_connection":true}}`.
   Confirm `connection.billing_mode` is `agent_plan`. Inspect
   `configuration_valid` and `generation_enabled` separately. This does not
   verify entitlement, quota or asset access.

For a Plan-capable local stdio installation, set `MCP_AUTH_MODE=local`,
`MCP_BILLING_MODE=agent_plan` and the private `BYTEPLUS_MODELARK_API_KEY`.
Set `AGENT_PLAN_GENERATION_ENABLED=true` only when authorized. Verify with
`ark_list_models` and `{"input":{}}` on stdio. Leave Platform base URLs unchanged.

Legacy `X-ModelArk-Agent-Plan-Api-Key` (HTTP) and `BYTEPLUS_AGENTPLAN_API_KEY`
(stdio) work only with explicit Plan connection mode and the corresponding
shared key field absent. Never supply both. Setup does not authorize a paid
call or a billing change.
