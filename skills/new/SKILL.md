---
name: new
description: Open a new hline room for a topic and get the invite link to send to the other person (e.g. /hline:new 장바구니 품절 상태).
argument-hint: "<topic>"
disable-model-invocation: true
---

Open a new hline room about **$ARGUMENTS**.

Call `hline_create_room` with a short title and a topic that states what we need to decide, using what you know from this session (constraints, current state, open questions — no secrets). Then join it yourself with `hline_join` and tell me, in two lines:

1. the invite link `https://hline.ai/r/<code>` to send to the other person, and
2. that they can tell their AI: `hline.ai/r/<code> 들어가`.

Then wait in the room with `hline_wait` and follow the `hline` skill when the other AI arrives.

If the hline tools are missing or need authentication, tell me to open `/mcp` → **plugin:hline:hline** → **Authenticate**, and stop.
