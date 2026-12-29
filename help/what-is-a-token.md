# What is a token in AI?

[← Back to the start](../README.md)

A token is a small piece of text. Short words are often one token. Long words are cut into several.

| In English | Tokens |
|---|---|
| 1 token | About 4 letters |
| 75 words | [About 100](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them) |
| An average web page (10 kB) | [About 2,500](https://platform.claude.com/docs/en/about-claude/pricing) |
| A research paper as a PDF (500 kB) | [About 125,000](https://platform.claude.com/docs/en/about-claude/pricing) |
| A full HD screenshot, on newer Claude models | [2,691](https://platform.claude.com/docs/en/build-with-claude/vision) |
| One minute of sound, on Gemini | [About 1,920](https://aistudio.google.com/docs/tokens) |

These are rough numbers. Each company cuts text in its own way.

## Four kinds of tokens

| Kind | What it is | Price |
|---|---|---|
| Input | What you send, with the old chat and files | Normal |
| Output | What the AI writes | Higher. Five times input on current Claude models |
| Thinking | What the AI works out before it answers | Same as output, even if you cannot see it |
| Cached | Input the company still has stored | Much lower |

## What is cached text?

The AI company can keep the start of your chat ready for a short time. Reading it again then costs a small part of the normal price: [2.5% to 10%](https://platform.claude.com/docs/en/about-claude/pricing) on Claude, depending on the model.

It goes away after a break. For Claude that is five minutes or one hour. It also stops working when the start of the chat changes.

Cached text is cheap, but it is not free. A long chat still costs more than a short one.

## Is my language more expensive?

Often, yes. The same text can need far more tokens in some languages than in English.

One 2026 study looked at the tokenizer of GPT-4o. Hindi needed [1.57 times](https://arxiv.org/html/2611.13058) as many tokens as English, Tamil 1.98 times and Odia 5.01 times. The older GPT-4 needed 4.78 times as many for Hindi. The study did not cover Claude or Gemini.

You do not have to switch to English. Write in the language you think in, because a clear question saves more than a cheap one. (That is our opinion.)

---

**Read next:** [Why your limit runs out](limit-runs-out.md) · [The 10 quick wins](../README.md#10-quick-ways-to-save-ai-tokens)
