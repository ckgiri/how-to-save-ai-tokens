# How to use fewer tokens in Cursor, GitHub Copilot and Codex: 14 tips

[← Back to the start](../README.md)

Cursor was [renamed Grok Build](https://testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window) on 30 November 2026. The tips below use the new name.

## For all of them

### 20. Start a new chat for each task
All three tools send the chat history again with each message.

**Saves:** no number published. Official advice from [GitHub](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage) and [Grok Build](https://docs.grok.com/build/agents-window/learn/working-with-agents).

### 21. Do not switch models in the middle
The saved copy of your chat belongs to one model. A new model must read everything again. If you want to switch, open a new chat.

**Saves:** GitHub charges cached text at [10% of the normal price](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage), and a switch loses that discount.

### 22. Turn off tools and MCP servers you do not need
Each one adds text to your messages.

**Saves:** no number published. Official advice from [GitHub](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage) and [OpenAI](https://learn.chatgpt.com/docs/pricing).

### 23. Plan with a strong model, build with a cheaper one
Let the strong model think. When the plan is clear, open a new chat and let a cheaper model follow it.

**Saves:** the long part of the work runs at the lower price. [GitHub's advice](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage).

### 24. Keep AGENTS.md short
Write what the AI cannot guess: how to build, how to test, unusual rules. Skip the tour of your folders.

**Saves:** a 2026 study found that these files raised cost by [over 20% on average](https://arxiv.org/abs/2602.11988) and did not generally help finish more tasks. A smaller study found [fewer output tokens](https://arxiv.org/abs/2601.20404) with the file, so test your own.

## Cursor (Grok Build)

### 25. Use included models for daily work
Included models use your weekly pool. Outside models, such as Claude, are paid from credit at their normal API price.

**Saves:** your credit. At list price, Claude Opus 5.6 costs [8 times as much](https://docs.grok.com/build/agents-window/models-and-pricing) as Composer 2.5.

### 26. Skip the Fast version when you can wait
Grok 4.7 Fast costs $4 per million input tokens. The normal one costs $2.

**Saves:** [half](https://docs.grok.com/build/agents-window/models-and-pricing).

### 27. Do not make every rule "Always Apply"
Rules can load only for certain files, or only when you mention them. Keep each file under 500 lines.

**Saves:** rules that do not fit the task stay out of the chat. [Source](https://docs.grok.com/build/agents-window/rules)

## GitHub Copilot

### 28. Shorten long sessions with `/compact`
It works in VS Code and in Copilot CLI. You can add a focus, such as `/compact focus on the login code`.

**Saves:** no number published. [Source](https://code.visualstudio.com/docs/agents/guides/optimize-usage)

### 29. Set a credit limit before a big task
Copilot CLI can stop and ask when a session reaches your limit. The limit is a soft one, so it can go slightly over.

**Saves:** you find a runaway task early. [Source](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage)

### 30. Ask Copilot where your credits went
Run `/chronicle:cost-tips` in VS Code, or `/chronicle cost-tips` in Copilot CLI.

**Saves:** it gives [tips based on your own use](https://code.visualstudio.com/docs/agents/guides/optimize-usage).

## Codex

### 31. Give it only the files it needs
OpenAI's advice is to limit the source material and say how long the result should be.

**Saves:** no number published. [Source](https://learn.chatgpt.com/docs/pricing)

### 32. Start with lower effort
OpenAI says higher effort uses more of your allowance and does not always give a better result.

**Saves:** no number published. [Source](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex)

### 33. Leave Fast mode off
Fast usually uses more of your allowance. On the Pro 500 plan, Ultrafast uses 8 times the normal amount for some models.

**Saves:** up to [8 times](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex) in that case.

---

**Read next:** [Rules for AGENTS.md](../help/rules-to-copy.md) · [Why your limit runs out](../help/limit-runs-out.md)
