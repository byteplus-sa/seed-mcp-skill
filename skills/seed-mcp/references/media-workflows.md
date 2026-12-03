# Seed MCP media workflows

## Use media references safely

Use a user-approved HTTPS reference that requires no embedded credential. For
Seedance, an existing `asset://` ID is also supported when the provider key has
access. Check the live schemas and model limits for reference types and formats.

Managed Files are a client-side workflow. `ark_file_upload`, `ark_file_get`
and `ark_file_list` can return signed URLs. Use them only through an integration
that keeps those values private and exposes file IDs, status and sanitized
errors. If a user has a local file or private URL, let them stage it directly
through their trusted client or provider interface.

The client can wait for the file to become active, then bind the reference to
generation outside model context. Report a processing failure using its file
ID and sanitized error. Seed MCP generation does not resolve a managed file ID
as a media input. If the client cannot bind a private reference securely, use
a user-approved public reference or an authorized Seedance asset ID when
available. Keep the original access URL private.

## Choose the right call and result

| Task | Inputs and delivery |
| --- | --- |
| Seedream image generation | Use `seedream_generate_image` with `prompt`. `dry_run=true` previews the request without creating media. The client handles image delivery. |
| Seedream image edit | Add `images` and describe the edit. Use a `point` or `bbox` on the first reference when needed. |
| Seedance video | Use `seedance_create_task` once. Save every accepted ID and poll `gen_task_get` through the client when the output can be handled privately. `gen_task_list` can locate recent tasks using provider-authorized metadata. |
| OmniHuman 2.0 portrait video | Submit a portrait and a driving audio track with `omnihuman_create_task`. Poll or cancel the accepted ID using the Vision tools below. |
| Seed Audio | Use `seed_audio_generate` with `text_prompt`. The tool returns scene audio and optional metadata. The client handles audio delivery. |
| Seed TTS | Use `seed_tts_generate` with either `text` or `ssml` and an authorized `voice_id`. Hosted speech is returned as native `AudioContent`; check whether the client can play or save it before synthesizing when that is required. |

The connected tool schema defines the exact `input` fields. Hosted Seedream and
Seedance output links typically expire after 24 hours and scene audio links after
about two hours. Let the client retrieve the media promptly and deliver it as a
native result or attachment. Apply private result handling to real Seedream
generation, Seed Audio generation, Seedance polling and OmniHuman polling. The client must filter
both structured and text results, including nested media and provider errors,
before they reach the model. Hosted TTS uses native audio and has no later
replay. For a local stdio connection, use advertised artifact and export
capabilities when applicable.

## OmniHuman 2.0 avatar video

1. Confirm the connection lists the three OmniHuman tools and the Vision key is
   configured privately. Use public HTTPS URLs the user has approved for provider
   access or let the trusted client bind private references. The image must be
   under 30 MB, 300–6000 pixels per side, with width/height from 0.4 to 2.5.
   Use a WAV or MP3 track under 15 MB and 4–300 seconds long. The tool schema
   lists image formats and supported prompt languages.
2. Submit one `omnihuman_create_task` request. An optional `prompt` guides the
   motion, scene or camera. `enable_watermark` defaults to true. Create has no
   dry run or built-in estimate and requires `DAILY_BUDGET_USD=0` on local stdio.
   Example arguments with public reference placeholders:

   ```json
   {"input":{"image_url":"https://media.example.com/portrait.png","audio_url":"https://media.example.com/narration.mp3","prompt":"The speaker looks at the camera."}}
   ```

3. Keep `task_id` and any diagnostic `request_id`. Use `omnihuman_get_task`
   through private result handling with `{"input":{"task_id":"TASK_ID"}}`.
   Poll `queued` and `running` with backoff. For `succeeded`, have the client
   download the temporary `video_url` within one hour. Stop on `failed`,
   `canceled`, `expired` or `not_found`. A task lookup can expire after
   12 hours.
4. To cancel a queued job after user authorization, send
   `{"input":{"task_id":"TASK_ID","confirm":true}}` to `omnihuman_cancel_task`.
   Cancellation can be declined if processing has started. Poll the same ID
   after an uncertain outcome. If submission was uncertain and no task ID
   arrived, retain any request ID for Vision support and avoid creating a
   replacement automatically. [OmniHuman 2.0 API](https://docs.byteplus.com/en/docs/byteplus-vision/omnihuman-2-0-video-generation)

## Recover an existing request

For Seedance, use accepted task IDs with `gen_task_get`. Inspect the MCP error flag, per-item
errors and status for each requested ID. An unresolved ID can coexist with
`all_terminal=true`. Retry eligible read failures with the server's poll interval
or bounded backoff. Reconcile timeouts and partial acceptance before any new
work. Request IDs are for diagnostics. Keep access credentials out of diagnostics.
