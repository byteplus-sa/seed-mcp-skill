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

## Custom SRT dubbing

Seed Audio 1.5 can dub from a UTF-8 target-language SRT hosted in
ModelArk-managed Files, with no separate TOS bucket. After the user authorizes
transfer of the selected SRT, upload it with the client-side `seed-mcp-upload`
helper or the ModelArk Files multipart API. Set `purpose=agent`. An existing
HTTPS SRT URL that ModelArk can fetch can be used directly for dubbing.

1. Use the ModelArk key throughout. Pass the returned file ID to `ark_file_get`
   until the file is `active` and has a `download_url`.
2. Bind the complete signed `download_url` privately to
   `dubbing_config.custom_subtitle.url` in `seed_audio_15_generate`. Set
   `custom_subtitle.format` to `srt`, `dubbing_config.target_language` to the
   SRT language, and `dubbing_video_url` to a fetchable HTTPS source video URL.
   The video can use a separate ModelArk Files `download_url`. Use file IDs
   for retrieval and HTTPS URLs for the dubbing inputs.
3. Keep each cue at most 15 seconds and within the video duration. Cues must
   be ordered and non-overlapping. Omit `glossaries` when supplying the SRT.
   The model uses the supplied text and timeline and skips automatic translation.

Request `include: ["video_url", "subtitles.srt"]` when the caller needs those
optional artifacts. The synchronous call returns expiring URLs. Check what the
provider returns, keep signed links in the client, and retain the generation ID
for diagnostics. [ModelArk dubbing input reference](https://ai.byteplus.com/ark/region%3Aap-southeast-1/docs/generate-audio-api)

## Choose the right call and result

| Task | Inputs and delivery |
| --- | --- |
| Seedream image generation | Use `seedream_generate_image` with `prompt`. `dry_run=true` previews the request without creating media. The client handles image delivery. |
| Seedream image edit | Add `images` and describe the edit. Use a `point` or `bbox` on the first reference when needed. |
| Seedance video | Use `seedance_create_task` once. Save every accepted ID and poll `gen_task_get` through the client when the output can be handled privately. `gen_task_list` can locate recent tasks using provider-authorized metadata. |
| Seed Audio | Use `seed_audio_generate` with `text_prompt`. The tool returns scene audio and optional metadata. The client handles audio delivery. |
| Seed TTS | Use `seed_tts_generate` with either `text` or `ssml` and an authorized `voice_id`. Hosted speech is returned as native `AudioContent`; check whether the client can play or save it before synthesizing when that is required. |

The connected tool schema defines the exact `input` fields. Hosted image and
video output links typically expire after 24 hours and scene audio links after
about two hours. Let the client retrieve the media promptly and deliver it as a
native result or attachment. Apply private result handling to real Seedream
generation, Seed Audio generation and Seedance polling. The client must filter
both structured and text results, including nested media and provider errors,
before they reach the model. Hosted TTS uses native audio and has no later
replay. For a local stdio connection, use advertised artifact and export
capabilities when applicable.

## Recover an existing request

Use accepted task IDs for video polling. Inspect the MCP error flag, per-item
errors and status for each requested ID. An unresolved ID can coexist with
`all_terminal=true`. Retry eligible read failures with the server's poll interval
or bounded backoff. Reconcile timeouts and partial acceptance before any new
work. Request IDs are for diagnostics. Keep access credentials out of diagnostics.
