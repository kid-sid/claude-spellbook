---
name: kling-ai-video
description: Orchestrate multi-shot storyboards, 1080p video, keyframe stills, Motion Control, and Omni-Reference scenes through the official Kling AI (Global) OAuth 2.1 MCP server and REST API.
---

# Kling AI Video & Multimodal MCP

Generate character-consistent 1080p videos, keyframe images, and multi-shot storyboards via `https://kling.ai/mcp/plugin` (`io.github.klingai-dev/kling-ai`).

## When to Activate

- Connecting an agent or IDE to the official Kling AI Streamable HTTP MCP endpoint (`https://kling.ai/mcp/plugin`)
- Planning multi-shot visual storyboards, camera movements, or product reveal sequences before rendering video
- Generating 1080p clips with `text_to_video`, `image_to_video`, `omni_ref_video`, or `motion_control`
- Maintaining recurring character or product identity across shots using Kling `Elements` (`element_create`, `element_list`)
- Enforcing human-in-the-loop credit confirmation and polling asynchronous `generation_id` tasks (`query_tasks`)
- Calling Kling AI Global REST endpoints (`https://api-singapore.klingai.com`) from Python, TypeScript, or Go

## Tool Selection

| Tool | Inputs | Best For |
| --- | --- | --- |
| `who_am_i` | None | Discovering active models, allowed durations, aspect ratios, and parameter schemas dynamically |
| `query_membership_and_credits` | None | Checking remaining credits before submitting any billable generation call |
| `text_to_image` / `image_to_image` | Prompt + optional reference images | Creating or refining exact keyframe stills before animating video |
| `text_to_video` | Prompt + model/duration/aspect | Synthesizing standalone 1080p scenes from cinematic camera and lighting prompts |
| `image_to_video` | Start/end frame + motion prompt | Animating verified product photography or approved storyboard keyframes |
| `omni_ref_video` | Mixed `@Element`, image, video, text | Preserving character, outfit, and product identity across multi-shot sequences |
| `motion_control` | Subject image + motion reference video | Transferring choreography or camera movement onto a target subject |
| `query_tasks` | `generation_id` | Polling asynchronous task state until final MP4 or image URLs resolve |

## MCP Registration & Client Patterns

### Claude Code & MCP Config

```bash
claude mcp add --transport http kling-ai https://kling.ai/mcp/plugin
```

### Credit-Safe Orchestration Pattern (Python, TypeScript, Go)

```python
# BAD: Hardcoding model parameters and firing billable generation without checking schema or user approval
await session.call_tool("text_to_video", {"model": "guessed-v1", "prompt": "make a shoe ad"})

# GOOD: Inspect live capabilities & credits first, require explicit approval, then poll query_tasks
caps = await session.call_tool("who_am_i", {})
credits = await session.call_tool("query_membership_and_credits", {})
assert user_confirmed_plan(caps, credits), "Abort before spending generation credits"
job = await session.call_tool(
    "image_to_video",
    {"image_url": approved_keyframe_url, "prompt": "Slow 50mm dolly-in, warm rim light", "duration": "5"},
)
```

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const transport = new StreamableHTTPClientTransport(new URL("https://kling.ai/mcp/plugin"), {
  requestInit: { headers: { Authorization: `Bearer ${process.env.KLING_OAUTH_ACCESS_TOKEN}` } },
});
const client = new Client({ name: "storyboard-worker", version: "1.0.0" });
await client.connect(transport);
const status = await client.callTool({ name: "query_tasks", arguments: { generation_id: generationId } });
```

```go
reqBody, _ := json.Marshal(map[string]any{
    "jsonrpc": "2.0",
    "id":      1,
    "method":  "tools/call",
    "params": map[string]any{
        "name":      "query_tasks",
        "arguments": map[string]any{"generation_id": generationID},
    },
})
req, _ := http.NewRequestWithContext(ctx, http.MethodPost, "https://kling.ai/mcp/plugin", bytes.NewReader(reqBody))
req.Header.Set("Authorization", "Bearer "+os.Getenv("KLING_OAUTH_ACCESS_TOKEN"))
req.Header.Set("Content-Type", "application/json")
req.Header.Set("Accept", "application/json, text/event-stream")
```

## Checklist

- [ ] Call `who_am_i` at session start instead of hardcoding model slugs, durations, or aspect ratios
- [ ] Verify available balance with `query_membership_and_credits` before queuing multi-shot batches
- [ ] Present prompt, model, aspect ratio, duration, and credit impact for explicit user confirmation prior to generation
- [ ] Generate and approve static keyframes (`text_to_image` / `image_to_image`) before running `image_to_video` on brand-critical shots
- [ ] Register recurring characters or products as `Elements` (`element_create` / `element_list`) for cross-shot consistency
- [ ] Keep Global (`https://kling.ai/mcp/plugin`) and China (`https://klingai.com/mcp/plugin`) OAuth tokens strictly isolated by region
- [ ] Poll `query_tasks` with bounded backoff and persist `generation_id` so interrupted sessions resume without duplicate spend
- [ ] Never trigger billable generation tools inside unattended retries or PostToolUse hooks
