---
name: seed-mcp
description: Use the connected BytePlus Seed MCP server to discover models, preview or generate Seedream images and Seedance videos, animate portraits from audio with OmniHuman 2.0, create Seed Audio soundscapes, synthesize exact text with Seed TTS, manage ModelArk reference files, and recover existing results. Use when the user names Seed MCP or selects it as the media tool.
---

# Seed MCP

## Connect and discover

1. Use the tools from the user's configured Seed MCP connection, under its
   existing name. The usual hosted connection name is `ark-seed`. For setup
   and discovery checks, read [Connection](references/connection.md).
2. Start with `ark_list_models` and `{"input":{}}` for a new generation
   workflow. Read `services` as well as `models`. Seed Audio appears in
   `services`. Discovery describes configuration and capability limits. Account
   authorization is determined by the provider. For an existing task or file ID,
   use its read tool directly.
3. Use live tool schemas and discovered limits for arguments. Send arguments
   inside `input` and call tools directly. Preserve an explicitly requested
   model and use its exact discovered ID where the tool accepts a model. For hosted Seedream or Seedance,
   omit `model` to use the service default when the user has no preference.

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
| Create a Seedance video | Submit once with `seedance_create_task`. Keep every accepted `task_id`, then poll with `gen_task_get`. Check model-specific limits and modes before sending references, editing, extending or using Draft. |
| Find an existing Seedance video | Use `gen_task_get` for known IDs. Use `gen_task_list` for recent tasks when an ID is missing. Match the task to the user's request before acting on it. |
| Animate a portrait with audio | Check that the connection lists `omnihuman_create_task`, `omnihuman_get_task` and `omnihuman_cancel_task`. Submit once with an `image_url` and an `audio_url`, then poll the accepted ID. See [OmniHuman workflow](references/media-workflows.md#omnihuman-20-avatar-video). |
| Generate scene audio | Use `seed_audio_generate` with a `text_prompt` that describes the desired scene, including speech, music or sound effects as applicable. |
| Speak exact text | Use `seed_tts_generate` with exactly one of `text` or `ssml` and an authorized `voice_id`. Preserve supplied wording. |
| Prepare a managed reference | Use the client-side managed Files workflow for private media. Use public HTTPS references approved for provider access or an authorized Seedance `asset://` ID in agent calls. |

For verbatim narration, set `text_normalization=false` when rewriting numbers
or dates would change the requested reading.

Match the requested count and configuration before submitting paid generation.
For a preview, use `dry_run=true` on Seedream or Seedance with the provider
key configured. Estimates are static, and previewing Draft promotion can read
the existing provider task. Audio and OmniHuman tools have no dry run. The example below
previews an image request without generating an image.

**`seedream_generate_image`**

```json
{"input":{"prompt":"A red ceramic cup on a wooden table in soft window light","dry_run":true}}
```

## Poll, recover and deliver

- Check `isError` first. Errors may be text-only. Also review `item_errors`,
  variation errors or task errors in a successful tool response. Keep accepted
  task and file IDs even alongside errors. Keep request IDs for diagnostics.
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
- For OmniHuman, use `omnihuman_get_task` with the original `task_id`. Poll queued
  or running jobs with backoff. Retrieve the successful video through the trusted
  client within one hour. To cancel queued work after user authorization, call
  `omnihuman_cancel_task` with that ID and `confirm=true`.
- For hosted Seedance polling use `persist_output=false`. Use client-managed
  delivery to attach or present generated media. Share only safely obtained
  status and IDs if secure delivery is unavailable. Keep signed URLs out of
  chat and shared logs.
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
