---
name: seed-mcp
description: Use the connected BytePlus Seed MCP server to discover models, preview or generate Seedream images and Seedance videos, create Seed Audio soundscapes, synthesize exact text with Seed TTS, transcribe audio files with Seed ASR 2.5, manage ModelArk reference files, and recover existing results. Use when the user names Seed MCP or selects it as the media tool.
---

# Seed MCP

## Connect and discover

1. Use the tools from the user's configured Seed MCP connection, under its
   existing name. The usual hosted connection name is `seed-mcp`. For setup
   and discovery checks, read [Connection](references/connection.md).
2. Start with `ark_list_models` and `{"input":{}}` for a new generation
   workflow. Read `services` as well as `models`. Seed Audio appears in
   `services`. Discovery describes configuration and capability limits. Account
   authorization is determined by the provider. For an existing task or file ID,
   use its read tool directly.
3. Use live tool schemas and discovered limits for arguments. Send arguments
   inside `input` and call tools directly. Preserve an explicitly requested
   model and use its exact discovered ID. For hosted image or video generation,
   omit `model` to use the service default when the user has no preference.
4. Omit unused filters. An empty `task_ids` list matches nothing. If the live
   schema rejects an option such as `dry_run`, preserve the requested preview
   and stop before making a paid call. Never drop an unsupported safety control
   to make a request succeed.

## Agent Plan billing

Use this path only when the connected schemas advertise `billing_mode` and
the user selects Agent Plan. An installed skill or local package does not
prove a hosted server has been upgraded or enabled for Plan generation.

- Select the user's [Plan connection](references/connection.md#agent-plan).
  Check `ark_list_models` with `{"input":{}}`. Use the exact public model ID.
  The connection selects the mode. An explicit `billing_mode` must match it.
- Keep `{task_id, billing_mode, model}` together, including IDs returned
  alongside errors. Recover tasks through the matching connection. Never
  infer the mode from an ID or switch to Platform after a Plan error.
- Configure only the Plan key in the shared ModelArk key field. Keep
  Platform endpoints off this connection. The independent client secret
  is optional. Speech, Audio 1.5 and Files keep their separate routes.
- Respect discovered Plan limits and `generation_enabled`. A disabled
  generation gate still permits authorized recovery of existing tasks.
  Initial Plan support excludes Draft, 4K, structured video edit/extend,
  transparent output, point/bbox edits, layers, Base64 output and `asset://`.
- Plan dry runs report AFP separately from USD. A null video AFP estimate is
  unavailable, not free. Quota or entitlement errors never authorize a
  fallback to separately billed Platform APIs, a different key, or a new
  submission after an uncertain result.

## Protect credentials and media access

Provider keys and signed media URLs are credentials. Keep them outside the
model context, including tool inputs and results visible to the model. Use the
client's private credential settings for provider keys. If a signed URL appears
in chat, leave it out of any reply, tool call and saved record. Before an
operation that can return a signed URL, verify that the client handles it
privately before exposing any result, progress or error to the model. Use safe
metadata, native attachments or non-secret handles bound to the client. When
the client lacks that capability, leave the operation to the user's direct
client workflow. Read [Media workflows](references/media-workflows.md) for
the affected tools, safe references and output handling.

## Choose the workflow

| Intent | Tools and behavior |
| --- | --- |
| Generate or edit an image | Use `seedream_generate_image`. For edits, pass the source in `images` and describe only the desired change. Use optional `point` or `bbox` for a targeted edit. |
| Create a video | Submit once with `seedance_create_task`. Keep every accepted `task_id`, then poll with `gen_task_get`. Check model-specific limits and modes before sending references, editing, extending or using Draft. |
| Find an existing video | Use `gen_task_get` for known IDs. Use `gen_task_list` for recent tasks when an ID is missing. Match the task to the user's request before acting on it. |
| Generate scene audio | Use `seed_audio_generate` with a `text_prompt` that describes the desired scene, including speech, music or sound effects as applicable. |
| Speak exact text | Use `seed_tts_generate` with exactly one of `text` or `ssml` and an authorized `voice_id`. Preserve supplied wording. |
| Transcribe an audio file | Follow [Seed ASR 2.5 file transcription](references/media-workflows.md#seed-asr-25-file-transcription). Retain a fresh UUID before one paid `seed_asr_create_task` call. Recover with `seed_asr_get_task` using the same Speech key. |
| Prepare a managed reference | Use the client-side managed Files workflow for private media. Use public HTTPS references approved for provider access or an authorized Seedance `asset://` ID in agent calls. |
| Translate or dub video | Use `seed_audio_15_generate` for automatic translation or a target-language SRT. For local subtitles, use [Custom SRT dubbing](references/media-workflows.md#custom-srt-dubbing). |

For verbatim narration, set `text_normalization=false` when rewriting numbers
or dates would change the requested reading.

Match the requested count and configuration before submitting paid generation.
For a preview, use `dry_run=true` on Seedream or Seedance with the provider
key configured. Estimates are static, and previewing Draft promotion can read
the existing provider task. Audio tools have no dry run. The example below
previews an image request without generating an image.

**`seedream_generate_image`**

```json
{"input":{"prompt":"A red ceramic cup on a wooden table in soft window light","dry_run":true}}
```

### Seedance 2.6 and 2.6 Flash

Both require Platform. On HTTP, check the [hosted route](references/connection.md#check-availability-without-generating-media)
for the exact model before a preview or submission.
If `ark_list_models` omits the requested model, stop and report the gap.
Never switch models or billing routes automatically. On HTTP, pass the
public ID as `model` and configure the matching header privately.
On stdio, use the exact discovered binding for the requested model.

| Variant | Public ID | Hosted endpoint header | ModelArk resolutions |
| --- | --- | --- | --- |
| 2.6 | `dreamina-seedance-2-6-261215` | `X-ModelArk-Seedance-26-Endpoint` | 720p, 1080p, 4k |
| 2.6 Flash | `dreamina-seedance-2-6-flash-261215` | `X-ModelArk-Seedance-26-Flash-Endpoint` | 480p, 720p, 1080p |

**Check the selected model's `video` limits.** [ModelArk](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/create-video-generation-task-api)
supports Flash 480p, MOV and audio-only references. Seed MCP 0.6.0 rejects
these three Flash options. Check every requested option against
`resolutions`, `output_formats` and `supports_audio_only_input`.
If an option is unavailable, stop and report the gap.

Both default to 720p and accept 4–30 seconds or `duration=-1` for auto.
Omit `draft` and `draft_task_id` on both. A Flash 480p render is a paid
generation and cannot be promoted. Use `dry_run=true` for a free settings
check. For budgeting use `preview.estimated_cost_usd`. If the server also
returns `preview.estimated_promotional_cost_usd`, check `preview.promotion_audience` and
[offer terms](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/model-pricing#video-pricing).
A dry run cannot confirm account access or discount eligibility.

## Poll, recover and deliver

- Check `isError` first. Errors may be text-only. Also review `item_errors`,
  variation errors or task errors in a successful tool response. Keep accepted
  task and file IDs even alongside errors. Keep diagnostic request IDs.
- For ASR, the submission `request_id` also serves as the `task_id`. Query
  that UUID even after uncertain delivery. Never resubmit to check progress.
  Save `results[]` privately on success. Treat `no_speech` as terminal.
- Poll accepted Seedance IDs with `gen_task_get` through the client's private
  result handling. Wait `recommended_poll_after_ms` between reads. An unresolved
  ID in `errors` can coexist with `all_terminal=true`. Continue polling active or
  unknown statuses.
  Back off before retrying eligible reads when the interval is absent. If an
  ID stays unresolved, report the ID and a sanitized error. Report failed,
  cancelled or expired tasks alongside any successes.
- After a timeout, lost response or `ambiguous_completion=true`, reconcile with
  existing IDs and read tools. A timeout can leave provider work running.
  Retry eligible status reads with backoff. Resume existing work before
  considering a fresh submission, and never automatically replay an uncertain
  create, upload, cancellation, deletion or synthesis. Omit `idempotency_key`.
- For hosted video polling use `persist_output=false`. Use client-managed
  delivery to attach or present generated media. Share only safely obtained
  status and IDs if secure delivery is unavailable. Keep signed URLs out of
  chat and shared logs.
- Read returned video settings from `tasks[].settings` when available.
  A null setting means unknown. Preserve explicit `false` and `0` values.
  Missing settings alone are no reason to resubmit a task.
- Save the hosted Seed TTS `AudioContent` at `content[0]` client-side. Use
  `structuredContent` for metadata. The native audio block is the deliverable.
  When saving is required, check native audio export support before synthesis.
  If delivery fails, report the limitation and keep any request ID. Keep Base64
  out of chat. For local stdio, use the artifact and export options advertised
  by the connected deployment. `output_path` and `overwrite` are stdio-only.
- For `gen_task_cancel_or_delete`, read the current status and obtain user
  authorization for the exact task and operation. Send the supported `mode`
  with `expected_status` and `confirm=true`. For `ark_file_delete`, wait for
  dependent generations and obtain user confirmation before sending `confirm=true`.
