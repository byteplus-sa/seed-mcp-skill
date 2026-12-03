# Seed MCP connection

## Configure in the client

Use the existing Seed MCP entry in the user's client. To connect the hosted
service for the first time, the user selects Streamable HTTP and enters the
MCP endpoint supplied by their operator. The usual connection name is `ark-seed`.
Where supported, set the client tool timeout to 660 seconds for the default
600-second server deadline.

Seed Audio 1.5 uses the ModelArk key for `seed_audio_15_generate` and Files
operations. Seed Audio 1.0 and Seed TTS use the Seed Speech key.

The user supplies any required credentials through the client's protected or
environment-backed header settings.

| Header | Purpose |
| --- | --- |
| `X-ModelArk-Api-Key` | Seedream, Seedance and managed Files |
| `X-Seed-Speech-Api-Key` | Seed Audio and Seed TTS |
| `X-MCP-Client-Secret` | Optional per-client admission separation |

Keep header values outside chat and model-visible tool arguments. Use the
configured connection and let the client apply its own credential settings.
Task and file access follow provider authorization. The optional client secret
affects admission only. Local stdio connections use server-side configuration.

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

On hosted image and video requests, omit `model` to use the service's default
route, or set the exact discovered public model ID the user requested. Use
discovered limits for duration, resolution, input media and supported modes.
