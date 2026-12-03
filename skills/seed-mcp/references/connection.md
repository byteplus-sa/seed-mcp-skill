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
| `X-ModelArk-Api-Key` | Seedream, Seedance and managed Files |
| `X-Seed-Speech-Api-Key` | Seed Audio and Seed TTS |
| `X-BytePlus-Vision-Api-Key` | OmniHuman 2.0 submit, poll and cancel |
| `X-MCP-Client-Secret` | Optional per-client admission separation |

Keep header values outside chat and model-visible tool arguments. Use the
configured connection and let the client apply its own credential settings.
Task and file access follow provider authorization. The optional client secret
affects admission only. Local stdio connections use server-side configuration.

### Configure OmniHuman 2.0

In BytePlus Access Key Management, select **API Key**, create a key, and copy
the **API Key Secret** into the protected `X-BytePlus-Vision-Api-Key` header
as its raw value. On local stdio, configure `BYTEPLUS_VISION_API_KEY` in
the server environment. Seed MCP constructs the upstream Bearer header for
Vision AI. This setup uses one API key and requires no AK/SK pair or ModelArk
endpoint. [Access Key Management](https://console.byteplus.com/iam/keymanage)
· [Vision AI API key instructions](https://docs.byteplus.com/en/docs/byteplus-vision/api-key-usage-instructions)

## Check availability without generating media

Use the client's tool list, then call `ark_list_models` with `{"input":{}}`.
Ordinary discovery requires no provider key, makes no provider calls and
returns `connection=null`. Check `models` and `services`. Seed Audio appears
under `services`. A model appearing in discovery describes configured
capabilities. Provider authentication and entitlement are checked separately.

For OmniHuman, confirm the connected server registers `omnihuman_create_task`,
`omnihuman_get_task` and `omnihuman_cancel_task` and reports `omnihuman` as
enabled. Its video model is `realman_avatar_picture_omni20_cv`. When a hosted
connection omits these tools, report that the deployment does not expose
OmniHuman yet. Installing a newer skill cannot enable server capabilities.

For hosted Seedream and Seedance configuration checks, use
`{"input":{"check_connection":true}}`. Omit `kind` to check both. This reports
header presence and route configuration. It makes no provider calls and covers
neither Vision nor Seed Speech credentials and is unavailable on local stdio. Share only the resulting
configuration status and fix missing settings in the client.

On hosted Seedream and Seedance requests, omit `model` to use the service's default
route, or set the exact discovered public model ID the user requested. Use
discovered limits for duration, resolution, input media and supported modes.
