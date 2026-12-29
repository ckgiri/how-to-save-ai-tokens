# CLAUDE.md and AGENTS.md rules that help save tokens

[← Back to the start](../README.md)

Copy this into `CLAUDE.md`, `AGENTS.md` or your Cursor rules. It is short on purpose, because the AI reads it every session.

```markdown
## Save tokens

- Read only the files you need. Search first, then open the matching part.
- Do not read lock files, build output, logs or node_modules unless asked.
- For long output, show only the errors or the last 100 lines.
- Change only what was asked. List other ideas in one line each.
- If the task is unclear, ask one question before you start.
- Run the smallest test that proves the change works.
- If the same fix fails twice, stop and tell me what you tried.
- Keep the final answer under 10 lines. No recap of the code.
```

Use the lines that fit, and delete the rest.

These rules are our own, based on the advice in this guide. We have not measured how much they save. The AI follows them most of the time, not every time.

## For ChatGPT, Claude or Gemini

Paste this into custom instructions:

```text
Answer first, then explain only if it helps.
Keep simple answers under 100 words.
Do not repeat my question.
If you are missing something important, ask me one question before you write a long answer.
If I am wrong about a fact, say so, even if the answer gets longer.
```

The last line matters. Some models [made more mistakes](myths.md#short-answers-are-always-better) when they were only told to be brief.

## A handover note for a new chat

Ask for this before you leave a long chat, then paste the answer into a new one:

```text
Write a note so a new chat can continue this work. At most 15 lines:
the goal, what is done, what we decided and why, the files that matter, the next step.
```

---

**Read next:** [Claude Code tips](../tips/claude-code.md) · [Token saving myths](myths.md)
