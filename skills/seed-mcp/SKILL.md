---
name: seed-mcp
description: Use the connected BytePlus Seed MCP server to discover models, preview or generate Seedream images and Seedance videos, create Seed Audio soundscapes, synthesize exact text with Seed TTS, manage ModelArk reference files, and recover existing results. Use when the user names Seed MCP or selects it as the media tool.
---

# Seed MCP

## Connect and discover

1. Use the tools from the user's configured Seed MCP connection, under its
   existing name. The hosted guide uses `ark-seed`. If the connection is
   missing, use the [client setup guide](https://byteplus-sa.github.io/seed-mcp-docs/setup/install/).
2. Start with `ark_list_models` and `{"input":{}}` for a new generation
   workflow. Read `services` as well as `models`. Seed Audio appears in
   `services`. Discovery describes configuration and capability limits. Account
   authorization is determined by the provider. For an existing task or file ID,
   use its read tool directly.
3. Use live tool schemas and discovered limits for arguments. Send arguments
   inside `input` and call tools directly. Preserve an explicitly requested
   model and use its exact discovered ID. For hosted image or video generation,
   omit `model` to use the service default when the user has no preference.

Hosted calls use provider keys configured privately in the MCP client.
`X-ModelArk-Api-Key` covers images, video and managed Files.
`X-Seed-Speech-Api-Key` covers Seed Audio and Seed TTS. An optional
`X-MCP-Client-Secret` separates admission limits. Provider permissions govern
task and file access. Keep all keys out of prompts, arguments, logs and shared
files. Use `check_connection=true` only for hosted image/video configuration
checks. See [connection checks](https://byteplus-sa.github.io/seed-mcp-docs/connection-checks/).

## Choose the workflow

| Intent | Tools and behavior |
| --- | --- |
| Generate or edit an image | Use `seedream_generate_image`. For edits, pass the source in `images` and describe only the desired change. Use optional `point` or `bbox` for a targeted edit. |
| Create a video | Submit once with `seedance_create_task`. Keep every accepted `task_id`, then poll with `gen_task_get`. Check model-specific limits and modes before sending references, editing, extending or using Draft. |
| Find an existing video | Use `gen_task_get` for known IDs. Use `gen_task_list` for recent tasks when an ID is missing. Match the task to the user's request before acting on it. |
| Generate scene audio | Use `seed_audio_generate` with a `text_prompt` that describes the desired scene, including speech, music or sound effects as applicable. |
| Speak exact text | Use `seed_tts_generate` with exactly one of `text` or `ssml` and an authorized `voice_id`. Preserve supplied wording. |
| Prepare a managed reference | Use `ark_file_upload` for an authorized HTTPS source. Keep the file ID and use `ark_file_get` until it returns `status="active"` with `download_url`. Pass the complete URL into the generation tool. Use `ark_file_list` for existing references. |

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

Hosted managed Files accept HTTPS URLs. For a local reference, use the
[ModelArk upload flow](https://byteplus-sa.github.io/seed-mcp-docs/files/#upload-a-local-file)
on the file-capable client. Stop polling if file processing fails and report
the file ID and returned error. Use an existing authorized `asset://` reference
only with Seedance and where the connected schema supports it.

## Poll, recover and deliver

- Check `isError` first. Errors may be text-only. Also review `item_errors`,
  variation errors or task errors in a successful tool response. Keep accepted
  task and file IDs even alongside errors. Keep request IDs for diagnostics.
- Poll every accepted video ID with `gen_task_get`. Wait the returned
  `recommended_poll_after_ms` between reads. An unresolved ID in `errors` can
  coexist with `all_terminal=true`. Continue polling active or unknown statuses.
  Back off before retrying eligible reads when the interval is absent. If an
  ID stays unresolved, report its lookup error. Report failed, cancelled or
  expired tasks alongside any successes.
- After a timeout, lost response or `ambiguous_completion=true`, reconcile with
  existing IDs and read tools. A timeout can leave provider work running.
  Retry eligible status reads with backoff. Resume existing work before
  considering a fresh submission, and never automatically replay an uncertain
  create, upload, cancellation, deletion or synthesis. Omit `idempotency_key`.
- For hosted video polling use `persist_output=false`. Save hosted image/video
  outputs before their links expire, typically in 24 hours. Save Seed Audio
  outputs within about two hours. Present the media or a usable download link
  with the host's supported controls. Keep signed URLs out of shared logs.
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

For exact fields and limits, read the relevant page in the
[hosted tool reference](https://byteplus-sa.github.io/seed-mcp-docs/capabilities/).
For errors and recovery, see
[calling tools](https://byteplus-sa.github.io/seed-mcp-docs/calling-tools/).
