# Seed MCP media workflows

## Use media references safely

Use a user-approved HTTPS reference that requires no embedded credential.
Check the live schemas and model limits for reference types and formats.
For an existing asset, follow [Seedance image assets](#seedance-image-assets).

Managed Files require Platform. `ark_file_upload`, `ark_file_get`
and `ark_file_list` can return signed URLs. Use them only through an integration
that keeps those values private and exposes file IDs, status and sanitized
errors. If a user has a local file or private URL, let them stage it directly
through their trusted client or provider interface.

The client can wait for the file to become active, then bind the reference to
generation outside model context. Report a processing failure using its file
ID and sanitized error. Seed MCP generation does not resolve a managed file ID
as a media input. Keep the original access URL private.

## Seedance image assets

For a user-authorized image already registered in the asset library, including
an Advanced Creation Rights portrait, pass the existing ID directly to
`seedance_create_task`. Confirm the type and intended role if unclear. An
asset group ID and a managed Files ID cannot substitute for an image asset.
Do not fetch, re-upload or publish the portrait, or request IAM keys.

- Prefix a bare `asset-EXAMPLE` with `asset://` once. Preserve an existing
  `asset://asset-EXAMPLE` as supplied. Keep real IDs out of shared examples.
- Platform supports authorized Seedance assets subject to model limits.
  On compatible Agent Plan deployments, use native assets only as
  `reference_image` on regular Seedance 2.5. Flash, first/last frames, video
  and audio references still require HTTPS on Plan. Preserve the user's
  selected model and role.
- When support is uncertain, preview the exact request with `dry_run=true`
  on the selected connection. If the deployment rejects it, stop and report
  the limitation. Never switch billing, drop the asset or substitute media.
  A successful preview confirms request validation only. The provider
  determines access at generation time.

For a new video guided by an image, prefer `omni_reference_task_type="reference"`.
This preview uses a placeholder. Replace it with the user's authorized asset
URI and confirm the public model ID through discovery.

```json
{
  "input": {
    "model": "dreamina-seedance-2-5-260628",
    "prompt": "The person in @Image1 gives a gentle nod.",
    "images": [
      {"kind": "url", "url": "asset://asset-EXAMPLE", "role": "reference_image"}
    ],
    "omni_reference_task_type": "reference",
    "resolution": "480p",
    "duration": 4,
    "ratio": "1:1",
    "generate_audio": false,
    "dry_run": true
  }
}
```

Direct API tests on Platform and Agent Plan Team Large verified one image
reference on regular Seedance 2.5. They did not verify Personal Plan asset
access, Team subscription support through MCP or hosted MCP generation.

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

Use the original connection and accepted task IDs for video polling. Inspect
the MCP error flag, per-item errors and status for each requested ID.
An unresolved ID can coexist with
`all_terminal=true`. Retry eligible read failures with the server's poll interval
or bounded backoff. Reconcile timeouts and partial acceptance before any new
work. Request IDs are for diagnostics. Keep access credentials out of diagnostics.
