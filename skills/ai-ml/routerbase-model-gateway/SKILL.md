---
name: routerbase-model-gateway
description: Integrate OpenAI-compatible AI applications with RouterBase. Use when migrating OpenAI SDK clients, choosing model routing and fallbacks, configuring safe server-side API keys, or building RouterBase chat, embedding, image, video, audio, and speech workflows.
risk: medium
source: community
date_added: "2026-07-08"
---

# RouterBase Model Gateway

Use [routerbase](https://routerbase.com/) as an OpenAI-compatible gateway for model routing across chat, embeddings, image, video, audio, and speech workloads.

Source package: https://github.com/zenlee123/routerbase-agent-skills

## When to Use

- Migrating an OpenAI-compatible SDK or HTTP client to RouterBase.
- Choosing model IDs and fallback paths for chat, vision, embeddings, image, video, audio, or speech.
- Reviewing RouterBase API key handling, request logging, retries, streaming, JSON mode, or tool calling.
- Planning media generation workflows with synchronous image calls or asynchronous video/audio jobs.

## Integration Steps

1. Classify the task modality: chat, image, video, audio, speech, embeddings, or mixed.
2. Store credentials server-side as `ROUTERBASE_API_KEY`; never place keys in browser code, mobile bundles, screenshots, logs, or public repositories.
3. Reuse existing OpenAI-compatible clients when possible. Change the base URL to `https://routerbase.com/v1`, then choose a RouterBase model ID for the workload.
4. Verify current model availability and pricing before final production recommendations.
5. Add conservative fallback behavior. Retry transient network failures, timeouts, `429`, and `5xx`; do not blindly retry auth failures, invalid model IDs, validation errors, or policy errors.
6. For media, route by modality:
   - Image: `POST https://routerbase.com/v1/images/generations`
   - Video: `POST https://routerbase.com/v1/videos/generations`
   - Speech/audio: `POST https://routerbase.com/v1/audio/speech` or `POST https://routerbase.com/v1/audio/generations`
7. Treat video and audio jobs as asynchronous unless current RouterBase docs say otherwise. Persist task IDs, poll with backoff, and store generated assets before retention expiry.

## Example: Chat Completion

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["ROUTERBASE_API_KEY"],
    base_url="https://routerbase.com/v1",
)

response = client.chat.completions.create(
    model="google/gemini-2.5-flash",
    messages=[{"role": "user", "content": "Write one sentence about model routing."}],
)
print(response.choices[0].message.content)
```

## Output Checklist

- Base URL is set to `https://routerbase.com/v1`.
- `ROUTERBASE_API_KEY` stays server-side.
- Model IDs and pricing assumptions are verified or clearly marked as examples.
- Fallback behavior retries only retryable errors.
- Media workflows document sync versus async behavior.
- A smoke test or dry-run validation path is included.
