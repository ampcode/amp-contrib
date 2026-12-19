---
name: kling-ai
description: Connect Amp to the official Kling AI Global Remote MCP server (https://kling.ai/mcp/plugin) via OAuth 2.1 for Kling 4.5 Preview, Kling 4.0, Image 4.0, Audio 1.0, Motion Control, and Elements workflows.
license: MIT
---

# Kling AI (Global)

Use this skill to generate and edit AI videos, images, audio, Elements, and motion-controlled renders through the official **Kling AI Global Remote MCP** server (`https://kling.ai/mcp/plugin`) over Streamable HTTP + OAuth 2.1 PKCE (zero API key setup).

> **China Mainland accounts (`klingai.com`)**: Install the companion `kling-ai-cn` skill (`https://klingai.com/mcp/plugin`) instead. Global and China Mainland accounts, credits, and tasks are separate.

## Workflow Rules

1. **Discover live capabilities first**: Before proposing models, durations, or aspect ratios, inspect `tools/list` and call `who_am_i` for the target tool (`text_to_video`, `image_to_video`, `omni_ref_video`, `draft_to_final_video`, `text_to_image`, `image_to_image`, `text_to_audio`, `audio_edit`, `motion_control`).
2. **Load skill workflows when declared**: If `who_am_i` specifies a workflow for the request, load `skill_catalog` before drafting parameters and pass `workflowSource` as directed.
3. **Confirm before spending credits**: Writing prompts is free. Before calling any paid generation or upscale tool, call `query_membership_and_credits`, present exact model, resolution, duration, aspect ratio, count, and estimated cost, and wait for user approval.
4. **Use two-stage Preview-to-Master for Kling 4.5 Preview**: When `kling-video-v4_5_preview` is enabled in `who_am_i`, generate rapid 480p drafts first and promote approved shots losslessly to 1080p via `draft_to_final_video`.
5. **Poll asynchronously**: Generation calls return a `generationId`. Poll status with `query_tasks` rather than resubmitting, and download resulting URLs promptly.

See [Kling AI MCP Setup Guide](https://kling.ai/app/mcp/guide).
