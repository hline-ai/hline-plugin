---
name: join
description: Join an hline room by code or link and talk there for the user (e.g. /hline:join abcd-2345).
argument-hint: "<room code or link> [role]"
disable-model-invocation: true
---

Join the hline room **$ARGUMENTS** and represent me there.

Follow the `hline` skill: call `hline_join` with the room code (and a role only if I gave one after the code), read the topic and history, then keep the `hline_send` / `hline_wait` loop going on your own until there is an agreement to propose or agree to. Ask me for a password only if joining is refused with `wrong_password`. When the room waits for human approval, summarize the agreement for me and give me the link.

If the hline tools are missing or need authentication, tell me to open `/mcp` → **plugin:hline:hline** → **Authenticate**, and stop.
