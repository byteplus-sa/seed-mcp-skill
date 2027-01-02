# Seed MCP connection

## Configure in the client

Use the existing Seed MCP entry in the user's client. To connect the hosted
service for the first time, the user selects Streamable HTTP and enters the
MCP endpoint supplied by their operator. The usual connection name is `seed-mcp`.
Where supported, set the client tool timeout to 660 seconds for the default
600-second server deadline.

The user supplies any required credentials through the client's protected or
environment-backed header settings.

| Header | Purpose |
| --- | --- |
| `X-MCP-Billing-Mode` | `modelark` (default) or `agent_plan` for the visual connection |
| `X-ModelArk-Api-Key` | Key for the selected visual mode. Use Platform for Seed Audio 1.5 and Files. |
| `X-Seed-Speech-Api-Key` | Seed Audio 1.0, Seed TTS and standard-file Seed ASR |
| `X-MCP-Client-Secret` | Optional per-client admission separation |

Keep header values outside chat and model-visible tool arguments. Use the
configured connection and let the client apply its own credential settings.
Task and file access follow provider authorization. The optional client secret
affects admission only. Local stdio connections use server-side configuration.

For local stdio, use private environment settings or explicitly select a
private dotenv file with an absolute `ARK_MCP_ENV_FILE` path or the server's
`--env-file` option. Avoid relying on the working directory. Keep credentials
out of command arguments. Environment settings override values in the file.

For [Seed ASR 2.5](media-workflows.md#seed-asr-25-file-transcription),
use the Speech header above on HTTP or configure
`BYTEPLUS_SEED_SPEECH_API_KEY` privately on local stdio. A public HTTPS
recording needs no ModelArk endpoint or storage setup. Speech has separate
billing from Agent Plan.

## Check availability without generating media

Use the client's tool list, then call `ark_list_models` with `{"input":{}}`.
Ordinary discovery requires no provider key, makes no provider calls and
returns `connection=null`. Check `models` and `services`. Seed Audio appears
under `services`. A model appearing in discovery describes configured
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

Use the same trusted HTTPS MCP URL with `X-MCP-Billing-Mode=agent_plan`.
Keep any existing Platform entry intact. Supply the subscriber's
[Agent Plan key](https://ai.byteplus.com/ark/region:ap-southeast-1/subscription/agent-plan)
privately through `X-ModelArk-Api-Key`. Never add Platform endpoint headers
or combine the shared key field with a legacy Plan key field.

`X-MCP-Client-Secret` is optional. If configured, use 32 independent random
bytes encoded as 64 lowercase hexadecimal characters. Never reuse a provider
key. Omit an unused header entirely. The hosted operator receives the
provider credential in memory for upstream forwarding. Use a trusted
operator and keep all values in private client settings.

Use `{"input":{"check_connection":true}}` for a hosted configuration check.
Verify the selected mode and check `generation_enabled` separately from
`configuration_valid`. This checks presence and conflicts only. It cannot
confirm authentication, quota, entitlement or billing.

For local stdio on a supporting package, configure `MCP_BILLING_MODE=agent_plan`
and set `BYTEPLUS_MODELARK_API_KEY` privately for that connection. An existing
Plan key field is supported only with explicit Plan mode and no shared key.
Local Plan connections allow discovery and authorized recovery by default.
Set `AGENT_PLAN_GENERATION_ENABLED=true` only with explicit permission to
enable previews and new generation. Setup alone does not authorize a paid
call, credential rotation or a change to the hosted service.
