<p align="center"><img src="assets/banner.svg" alt="How to Save AI Tokens: 59 tips for Claude, ChatGPT, Cursor and more" width="100%"></p>

<h1 align="center">How do I use fewer AI tokens?</h1>

<p align="center">Hit your limit too early, or got a big AI bill? These habits help, and most take a few seconds.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
  <a href="https://github.com/ckgiri/how-to-save-ai-tokens/stargazers"><img src="https://img.shields.io/github/stars/ckgiri/how-to-save-ai-tokens?style=social" alt="GitHub stars"></a>
</p>

## Why do tokens run out so fast?

An AI has no memory between messages. Each time you press Enter, the app sends the **whole chat** again: every question, every answer, every file.

So question 20 costs far more than question 1. Most of the tips here come down to one thing: **send less old stuff.**

## 10 quick wins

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

## Find your tool

| I use | Go to |
|---|---|
| Claude Code | [19 tips](tips/claude-code.md) |
| Cursor (now Grok Build), GitHub Copilot or Codex | [14 tips](tips/coding-tools.md) |
| ChatGPT, Claude or Gemini in the browser or on a phone | [12 tips](tips/chat-apps.md) |
| An API, for my own app | [14 tips](tips/api.md) |

| I want to | Go to |
|---|---|
| Know what a token is | [Tokens in simple words](help/what-is-a-token.md) |
| Copy ready-made rules into my project | [Rules to copy](help/rules-to-copy.md) |
| Know which popular tips do not work | [Myths](help/myths.md) |

## How much can I save?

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

## Questions people ask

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

## How this was checked

Checked on **30 December 2026**. Prices, limits and menus change often, so follow the source link before you make a big decision.

- Most tips come from the official help pages of Anthropic, OpenAI, Google, GitHub and Grok Build.
- Where a number was published, the tip shows it. Where none was, the tip says so.
- Our own opinions are marked as opinions.
- We did not run our own speed or cost tests.

Found something old or wrong? [Tell us](https://github.com/ckgiri/how-to-save-ai-tokens/issues) and add a link if you have one. [How to help](CONTRIBUTING.md).

This guide is independent. No AI company paid for it or approved it. Free to use under the [MIT License](LICENSE).
