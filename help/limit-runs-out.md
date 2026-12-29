# Why does my AI usage limit run out so fast?

[← Back to the start](../README.md)

Find what matches your day, then try the fix. The first two rows are the best place to start.

| What you see | Likely reason | Fix |
|---|---|---|
| Small questions use a lot | The chat is very long, and all of it is sent each time | New chat, or `/clear` in Claude Code |
| The first message after lunch uses a lot | The [cached copy](what-is-a-token.md#what-is-cached-text) of your chat has expired | Finish or compact before a break |
| Usage goes up while you are away | A loop, a scheduled task or a background agent is running | Stop the ones you do not need |
| One task used far more than usual | High effort, a big model, or many subagents | Normal effort, and a smaller model for easy parts |
| A new session already holds a lot of text | Long rules files, or many MCP servers | Shorten the files and turn servers off |
| Usage jumped after you added a file | A long PDF or large images | Share only the pages you need |
| You switched models and usage jumped | The new model had to read the whole chat again | Choose the model at the start |

## Claude Code usage limit reached

1. Type `/usage`. It shows what used your limit in the last 24 hours or 7 days, and suggests changes.
2. Type `/context`. It shows what fills the current chat.
3. Read when the limit resets. The session limit and the weekly limit are shared by all models, so changing the model does not bring them back.
4. If the message names only Opus or only Sonnet, [changing the model does help](https://code.claude.com/docs/en/costs).

More: [Claude Code tips](../tips/claude-code.md)

## ChatGPT limit reached

1. Open Settings → Usage to see what is left and when it resets.
2. Use Instant for simple text questions. OpenAI says those replies [do not count](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex) toward your allowance.
3. Keep higher thinking and image making for the work that needs them.

More: [ChatGPT, Claude and Gemini tips](../tips/chat-apps.md)

## Gemini limit reached

1. Open Settings → Usage limits.
2. Start a new chat. Google counts long chats as [heavier use](https://support.google.com/gemini/answer/16275805?hl=en).
3. Wait before you use Deep Research, images or video. Google rates them as high use.

## Cursor (Grok Build) or Copilot credits gone

1. Look at which model you used. Outside models in Grok Build are paid from [credit](https://docs.grok.com/build/agents-window/models-and-pricing), and included ones use the weekly pool.
2. In Copilot, open the AI usage page in your billing settings.
3. Set a credit limit before the next big task.

More: [Cursor, Copilot and Codex tips](../tips/coding-tools.md)

## API bill too high

1. Check that caching works. Cached tokens should not be zero.
2. Look for one key or one job that is growing.
3. Move work that can wait to a batch, at half the price.

More: [API tips](../tips/api.md)
