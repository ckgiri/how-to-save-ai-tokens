<p align="center"><img src="assets/banner.svg" alt="How to Save AI Tokens: 59 tips for Claude, ChatGPT, Cursor and more" width="100%"></p>

<h1 align="center">How to save AI tokens</h1>

<p align="center">59 simple ways to use fewer tokens in Claude Code, Cursor, GitHub Copilot, ChatGPT, Gemini and AI APIs.<br>Reach your limit later, or pay a smaller bill.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
</p>

<p align="center">
  <a href="#10-quick-ways-to-save-ai-tokens">Quick wins</a> ·
  <a href="#tips-for-your-ai-tool">Tips by tool</a> ·
  <a href="help/limit-runs-out.md">My limit ran out</a> ·
  <a href="help/rules-to-copy.md">Rules to copy</a> ·
  <a href="#all-59-tips">All 59 tips</a>
</p>

## Why do AI tokens run out so fast?

A token is a small piece of text, about 4 letters in English. AI tools count them to set your limit or your bill.

An AI has no memory between messages. Each time you press Enter, the app sends the **whole chat** again: every question, every answer, every file.

So question 20 costs far more than question 1. Most of the tips here come down to one thing: **send less old stuff.**

## 10 quick ways to save AI tokens

| | Do this | Why it works |
|---|---|---|
| 1 | Start a new chat for each new topic | The old chat stops being sent with every message |
| 2 | Use a smaller model for easy work | On the Claude API, Sonnet costs half as much as Opus |
| 3 | Keep thinking or effort at the normal level | Thinking is charged like written text, the most expensive kind |
| 4 | Say exactly what you want, and where | "Fix the login check in auth.ts" reads far fewer files than "fix my app" |
| 5 | Put all your questions in one message | Five messages send the chat five times |
| 6 | Ask for the length you need | A long memo cost 2.8 times as much as a one-line answer in [one test](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) |
| 7 | Paste the part that matters | A 500 kB research PDF is about [125,000 tokens](https://platform.claude.com/docs/en/about-claude/pricing) |
| 8 | Turn off tools and MCP servers you do not use | Many apps send their descriptions with every message |
| 9 | Keep CLAUDE.md, AGENTS.md and rules short | They are read in every session |
| 10 | Stop it early when it goes wrong | You pay for the wrong work, then for the repair |

> **Only have one minute?** Do number 1. It is free, and it works in every AI app.

## Tips for your AI tool

| I use | Go to |
|---|---|
| Claude Code | [Save tokens in Claude Code](tips/claude-code.md) |
| Cursor (now Grok Build), GitHub Copilot or Codex | [Use fewer tokens in Cursor, Copilot and Codex](tips/coding-tools.md) |
| ChatGPT, Claude or Gemini, on the web or a phone | [Make your chat limit last longer](tips/chat-apps.md) |
| An API, for my own app | [Reduce AI API costs](tips/api.md) |

| I want to | Go to |
|---|---|
| Find out why my limit ran out | [Why your usage limit runs out so fast](help/limit-runs-out.md) |
| Copy rules for CLAUDE.md or AGENTS.md | [Rules that help save tokens](help/rules-to-copy.md) |
| Know what a token is | [What is a token in AI?](help/what-is-a-token.md) |
| Know which popular tips do not work | [Token saving myths](help/myths.md) |

## How much can you save?

It depends on what you do now. These are published tests and prices, with their source.

| Change | Result | Source |
|---|---|---|
| Prompt caching on a long research task | $40.58 down to $5.64 per task | [Anthropic](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) |
| Loading tools only when needed, with 502 tools | 45% less | [Anthropic](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) |
| Asking for a one-line answer in place of two lines | 13% less | [Anthropic](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) |
| Trying low effort first, then high only for failures | About 40% less, same quality | [Anthropic](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) |
| Sending work that can wait as a batch | 50% less | [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/guides/batch) |

Anthropic sells Claude, and it ran these tests itself. Your numbers will be different, so check your usage page before and after.

### See it with simple numbers

Say each question and answer adds 500 tokens to the chat.

| | Old text sent again |
|---|---|
| One chat with 20 questions | 95,000 tokens |
| Two chats with 10 questions each | 45,000 tokens |

Same 20 questions, 53% less. This is our own sum, before any discount for [cached text](help/what-is-a-token.md#what-is-cached-text).

## All 59 tips

Open your tool, then pick a tip.

<details>
<summary><b>Claude Code (19 tips)</b></summary>

1. [Type `/clear` between tasks](tips/claude-code.md#1-type-clear-between-tasks)
2. [Use `/compact` at a natural break](tips/claude-code.md#2-use-compact-at-a-natural-break)
3. [Compact before a break, not after](tips/claude-code.md#3-compact-before-a-break-not-after)
4. [Go back with `/rewind` when a path fails](tips/claude-code.md#4-go-back-with-rewind-when-a-path-fails)
5. [After two failed corrections, start again](tips/claude-code.md#5-after-two-failed-corrections-start-again)
6. [Ask side questions with `/btw`](tips/claude-code.md#6-ask-side-questions-with-btw)
7. [Name the file and the problem](tips/claude-code.md#7-name-the-file-and-the-problem)
8. [Plan first for big changes](tips/claude-code.md#8-plan-first-for-big-changes)
9. [Press Esc when it goes the wrong way](tips/claude-code.md#9-press-esc-when-it-goes-the-wrong-way)
10. [Give it a way to check itself](tips/claude-code.md#10-give-it-a-way-to-check-itself)
11. [Keep CLAUDE.md under 200 lines](tips/claude-code.md#11-keep-claudemd-under-200-lines)
12. [Move long instructions into skills](tips/claude-code.md#12-move-long-instructions-into-skills)
13. [Turn off MCP servers you do not use](tips/claude-code.md#13-turn-off-mcp-servers-you-do-not-use)
14. [Pick the model for the job](tips/claude-code.md#14-pick-the-model-for-the-job)
15. [Choose model and effort at the start](tips/claude-code.md#15-choose-model-and-effort-at-the-start)
16. [Lower the effort for simple tasks](tips/claude-code.md#16-lower-the-effort-for-simple-tasks)
17. [Be careful with subagents and agent teams](tips/claude-code.md#17-be-careful-with-subagents-and-agent-teams)
18. [Stop loops you no longer need](tips/claude-code.md#18-stop-loops-you-no-longer-need)
19. [Filter long logs before Claude reads them](tips/claude-code.md#19-filter-long-logs-before-claude-reads-them)

</details>

<details>
<summary><b>Cursor, GitHub Copilot and Codex (14 tips)</b></summary>

20. [Start a new chat for each task](tips/coding-tools.md#20-start-a-new-chat-for-each-task)
21. [Do not switch models in the middle](tips/coding-tools.md#21-do-not-switch-models-in-the-middle)
22. [Turn off tools and MCP servers you do not need](tips/coding-tools.md#22-turn-off-tools-and-mcp-servers-you-do-not-need)
23. [Plan with a strong model, build with a cheaper one](tips/coding-tools.md#23-plan-with-a-strong-model-build-with-a-cheaper-one)
24. [Keep AGENTS.md short](tips/coding-tools.md#24-keep-agentsmd-short)
25. [Use included models for daily work](tips/coding-tools.md#25-use-included-models-for-daily-work)
26. [Skip the Fast version when you can wait](tips/coding-tools.md#26-skip-the-fast-version-when-you-can-wait)
27. [Do not make every rule "Always Apply"](tips/coding-tools.md#27-do-not-make-every-rule-always-apply)
28. [Shorten long sessions with `/compact`](tips/coding-tools.md#28-shorten-long-sessions-with-compact)
29. [Set a credit limit before a big task](tips/coding-tools.md#29-set-a-credit-limit-before-a-big-task)
30. [Ask Copilot where your credits went](tips/coding-tools.md#30-ask-copilot-where-your-credits-went)
31. [Give it only the files it needs](tips/coding-tools.md#31-give-it-only-the-files-it-needs)
32. [Start with lower effort](tips/coding-tools.md#32-start-with-lower-effort)
33. [Leave Fast mode off](tips/coding-tools.md#33-leave-fast-mode-off)

</details>

<details>
<summary><b>ChatGPT, Claude and Gemini apps (12 tips)</b></summary>

34. [Open a new chat for a new topic](tips/chat-apps.md#34-open-a-new-chat-for-a-new-topic)
35. [Ask everything in one message](tips/chat-apps.md#35-ask-everything-in-one-message)
36. [Edit your message, do not correct it below](tips/chat-apps.md#36-edit-your-message-do-not-correct-it-below)
37. [Give the details at the start](tips/chat-apps.md#37-give-the-details-at-the-start)
38. [Paste the page, not the book](tips/chat-apps.md#38-paste-the-page-not-the-book)
39. [Crop your screenshots](tips/chat-apps.md#39-crop-your-screenshots)
40. [Take a short summary to a new chat](tips/chat-apps.md#40-take-a-short-summary-to-a-new-chat)
41. [Use Instant for everyday questions](tips/chat-apps.md#41-use-instant-for-everyday-questions)
42. [Save higher thinking and images for when you need them](tips/chat-apps.md#42-save-higher-thinking-and-images-for-when-you-need-them)
43. [Put files you use often in a project](tips/chat-apps.md#43-put-files-you-use-often-in-a-project)
44. [Let Claude look up old chats](tips/chat-apps.md#44-let-claude-look-up-old-chats)
45. [Use Deep Research and video only when needed](tips/chat-apps.md#45-use-deep-research-and-video-only-when-needed)

</details>

<details>
<summary><b>Claude, OpenAI and Gemini APIs (14 tips)</b></summary>

46. [Turn on prompt caching](tips/api.md#46-turn-on-prompt-caching)
47. [Put fixed text first and changing text last](tips/api.md#47-put-fixed-text-first-and-changing-text-last)
48. [Check that the cache really works](tips/api.md#48-check-that-the-cache-really-works)
49. [Send work that can wait as a batch](tips/api.md#49-send-work-that-can-wait-as-a-batch)
50. [Load tools only when needed](tips/api.md#50-load-tools-only-when-needed)
51. [Let code read big data files](tips/api.md#51-let-code-read-big-data-files)
52. [Make images smaller](tips/api.md#52-make-images-smaller)
53. [Ask for a short format](tips/api.md#53-ask-for-a-short-format)
54. [Remove old instructions](tips/api.md#54-remove-old-instructions)
55. [Try a lower effort](tips/api.md#55-try-a-lower-effort)
56. [Start low, then repeat only the failures](tips/api.md#56-start-low-then-repeat-only-the-failures)
57. [Try a smaller or newer model](tips/api.md#57-try-a-smaller-or-newer-model)
58. [Count tokens before you send](tips/api.md#58-count-tokens-before-you-send)
59. [Set a spending limit](tips/api.md#59-set-a-spending-limit)

</details>

## Questions people ask

<details>
<summary><b>How do I reduce token usage in Claude Code?</b></summary>

Type `/clear` between tasks, keep CLAUDE.md under 200 lines, and name the file you want changed. Then run `/usage` to see what uses the most. [All Claude Code tips](tips/claude-code.md)

</details>

<details>
<summary><b>How many words is 1,000 tokens?</b></summary>

About 750 words in English, using [OpenAI's rule](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them) that 100 tokens are about 75 words. Many other languages need more tokens. [See examples](help/what-is-a-token.md)

</details>

<details>
<summary><b>Are output tokens more expensive than input tokens?</b></summary>

Yes, on every current Claude model. Output costs [five times as much](https://platform.claude.com/docs/en/about-claude/pricing) as input there. Hidden thinking is charged as output too.

</details>

<details>
<summary><b>I pay a monthly plan. Do tokens still matter?</b></summary>

Yes. You do not get a bill per token, but your limits fill up faster when you send more. Fewer tokens means more work before the limit.

</details>

<details>
<summary><b>Will the answers get worse?</b></summary>

Not from most of these tips. A clean chat often gives better answers, because old text can distract the AI. Two changes can hurt quality: a smaller model and lower effort. Try those on easy work first.

</details>

<details>
<summary><b>Is it better to clear the chat or compact it?</b></summary>

Clear it when the next task is new. Compact it when you still need the story so far. Compacting makes a summary, and writing that summary uses tokens too.

</details>

<details>
<summary><b>Where can I see how much I have used?</b></summary>

- **Claude Code:** type `/usage`
- **Claude:** Settings → Usage
- **ChatGPT:** Settings → Usage
- **Gemini:** Settings → Usage limits
- **GitHub Copilot:** the AI usage page in your billing settings

</details>

<details>
<summary><b>Does saying "please" and "thank you" waste tokens?</b></summary>

A few words inside a message cost almost nothing. A separate message that only says "thanks" is different: it sends the whole chat again.

</details>

<details>
<summary><b>Do I need a token saving tool or plugin?</b></summary>

Try the free habits first. A tool can also add its own text to every message, so compare your usage page before and after you install one.

</details>

## More free guides

- [Turn off AI training](https://github.com/ckgiri/turn-off-ai-training): stop apps from training AI on your data
- [AI agent disasters](https://github.com/ckgiri/ai-agent-disasters): 40 true stories with sources

## How this was checked

Checked on **30 December 2026**. Prices, limits and menus change often, so follow the source link before you make a big decision.

- Most tips come from the official help pages of Anthropic, OpenAI, Google, GitHub and Grok Build.
- Where a number was published, the tip shows it. Where none was, the tip says so.
- Our own opinions are marked as opinions.
- We did not run our own speed or cost tests.

If this guide saved you some tokens, a star helps other people find it.

Found something old or wrong? [Tell us](https://github.com/ckgiri/how-to-save-ai-tokens/issues) and add a link if you have one. [How to help](CONTRIBUTING.md).

This guide is independent. No AI company paid for it or approved it. Free to use under the [MIT License](LICENSE).
