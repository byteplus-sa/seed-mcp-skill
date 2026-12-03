# Seed MCP Agent Skill

Install `seed-mcp` to give your agent workflows for Seedream images, Seedance
video, OmniHuman 2.0 avatar video, Seed Audio, Seed TTS, and ModelArk reference files. The skill uses your
existing MCP connection and teaches the agent to recover tasks and save results.
Read the [skill instructions](skills/seed-mcp/SKILL.md). The skill also appears
on skills.sh as `byteplus-sa/seed-mcp-skill/seed-mcp`.

## Install

Run this from the project where you want the skill available. The Skills CLI
requires Node.js 22.20 or later, npm and Git.

```bash
npx skills add byteplus-sa/seed-mcp-skill --skill seed-mcp
```

Select your agent when prompted. Add `-g` to make the skill available across
your projects. For manual installation, copy `skills/seed-mcp/` into the skill
directory supported by your client.

Configure your MCP connection and provider keys in your client. See the bundled
[connection guide](skills/seed-mcp/references/connection.md).

## OmniHuman 2.0 availability

On a connection that lists the OmniHuman tools, your agent can submit a portrait
and driving audio, poll the accepted task, or cancel a queued task. Hosted MCP
uses a BytePlus Vision API Key. Check the live tool list and `ark_list_models`
before requesting generation. Installing this skill leaves the server's tool
inventory unchanged. [Vision API key setup](skills/seed-mcp/references/connection.md)

## Try it

```text
Use the seed-mcp skill and my Seed MCP connection. Show the available media
services and models using discovery only. Do not generate or upload anything.
```

For media inputs, delivery and private reference handling, see the bundled
[media workflows](skills/seed-mcp/references/media-workflows.md). Use the live
tool schemas for exact tool fields and current capabilities.
