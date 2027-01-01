# Seed MCP connection

## Configure in the client

Use the existing Seed MCP entry in the user's client. To connect the hosted
service for the first time, the user selects Streamable HTTP and enters the
MCP endpoint supplied by their operator. The usual connection name is `ark-seed`.
Where supported, set the client tool timeout to 660 seconds for the default
600-second server deadline.

The user supplies any required credentials through the client's protected or
environment-backed header settings.

| Header | Purpose |
| --- | --- |
| `X-ModelArk-Api-Key` | Platform Seedream/Seedance, Seed Audio 1.5 and managed Files |
| `X-Seed-Speech-Api-Key` | Seed Audio 1.0, Seed TTS and standard-file Seed ASR |
| `X-MCP-Client-Secret` | Optional per-client admission separation |

Keep header values outside chat and model-visible tool arguments. Use the
configured connection and let the client apply its own credential settings.
Task and file access follow provider authorization. The optional client secret
affects admission only. Local stdio connections use server-side configuration.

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

Use a separate user-level connection such as `seed-agent-plan` to the
operator-approved HTTPS MCP endpoint. The subscriber obtains their dedicated
key in the [Agent Plan console](https://ai.byteplus.com/ark/region:ap-southeast-1/subscription/agent-plan)
and enters it privately in the client's secret or environment-backed settings:

| Header | Private source example |
| --- | --- |
| `X-ModelArk-Agent-Plan-Api-Key` | `SEED_MCP_AGENT_PLAN_KEY` |
| `X-MCP-Client-Secret` | `SEED_MCP_CLIENT_SECRET` |

The independent client secret is required for Plan HTTP and contains 32 random
bytes encoded as 64 lowercase hex. It remains optional for existing Platform
and Speech routes. Never reuse the Plan key as the client secret. Do not put
actual values in chat, tool arguments, shell commands or shared configuration.

Do not attach a Platform key or private ModelArk endpoint headers to this
connection. A Coding Plan key is not an Agent Plan key. The hosted operator
receives the live credential in memory for upstream forwarding; use only a
trusted operator. The Plan route sends it only to the dedicated
`https://ark.ap-southeast.bytepluses.com/api/plan/v3` base.

Verify configuration with
`{"input":{"billing_mode":"agent_plan","check_connection":true}}`.
This checks presence and conflicts, not subscription authentication, quota,
entitlement or billing. Inspect `generation_enabled` separately from
`configuration_valid`. Retain the same mode for subsequent task recovery.

For local stdio on a supporting package, use private client environment
`BYTEPLUS_AGENTPLAN_API_KEY` and explicit
`AGENT_PLAN_GENERATION_ENABLED=true`. Keep existing Platform settings
unchanged. Setup does not authorize a live generation, credential rotation,
or hosted feature enablement.
