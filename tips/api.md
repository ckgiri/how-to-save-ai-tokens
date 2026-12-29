# How to reduce Claude, OpenAI and Gemini API costs: 14 tips

[← Back to the start](../README.md)

This page is for people who build with an AI API. It names settings but has no code. Each source link has the examples.

**Count the cost of a finished task, not of one request.** A cheap model that fails twice can cost more than a better one that works the first time.

## Do these first. They do not lower quality

### 46. Turn on prompt caching
The start of your request is stored, and reading it again is much cheaper.

| Company | Price of cached text | Shortest text it stores |
|---|---|---|
| Claude | [2.5% to 10%](https://platform.claude.com/docs/en/about-claude/pricing) of the normal input price | [512 to 4,096 tokens](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), depending on the model |
| OpenAI | [5% or 10%](https://developers.openai.com/api/docs/guides/prompt-caching) on GPT-5.6 and later | 1,024 tokens |
| Gemini | [5% to 20%](https://aistudio.google.com/docs/caching) | 2,048 or 4,096 tokens |

**Saves:** in one Anthropic test, a research task fell [from $40.58 to $5.64](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence). Storing the text can cost extra: 1.25 times the input price on Claude, and the same on GPT-5.6 and later. Gemini 4 adds that charge from 12 January 2027.

### 47. Put fixed text first and changing text last
Caching compares your request from the beginning. One changed letter near the top means everything after it is read at full price. Keep the date, the user name and the question at the end.

**Saves:** in a 100,000 token Claude chat, editing the system prompt cost up to $1.26 for one request. Adding the same change as a message cost [up to $0.026](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

### 48. Check that the cache really works
Look at the cached token count in the reply. Zero every time means something at the top keeps changing.

**Saves:** Anthropic saw a median of [84% of input read from cache](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) in real agent loops. If yours is far lower, look for the cause.

### 49. Send work that can wait as a batch
Reports, labels and night jobs do not need an instant answer. Results come within 24 hours.

**Saves:** 50% on [Claude](https://platform.claude.com/docs/en/about-claude/pricing) and [OpenAI](https://developers.openai.com/api/docs/guides/batch).

### 50. Load tools only when needed
If you have many tools, use tool search so their descriptions stay out until they are wanted.

**Saves:** 45% with 502 tools, and [almost nothing with 7](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

### 51. Let code read big data files
Do not paste a spreadsheet into the prompt. Upload it and let the AI run code on it.

**Saves:** in one test, a pasted file cost $5.01 and got 7 of 25 answers right. With code it cost $0.40 and got [25 of 25](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

### 52. Make images smaller
Resize them before you send them, but keep any text readable.

**Saves:** on newer Claude models, a 4K image is 4,784 tokens. A 1000 by 1000 image is [1,296](https://platform.claude.com/docs/en/build-with-claude/vision).

### 53. Ask for a short format
Say "one line" or "at most 5 points". Output costs five times as much as input on current Claude models.

**Saves:** 39% fewer output tokens and [13% lower cost](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) in one test. Accuracy stayed in the same range.

### 54. Remove old instructions
Lines like "check your answer twice" were written for older models. Newer ones often do it anyway, and you pay for both.

**Saves:** [14%](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) in a support desk test.

## Then try these. Check the quality

### 55. Try a lower effort
Lower effort means less thinking and fewer steps.

**Saves:** on Anthropic's coding test, low cost about half as much as medium and [solved 5.4 points fewer](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

### 56. Start low, then repeat only the failures
This needs a clear pass or fail check, such as a test.

**Saves:** $0.17 a task against $0.29 for high effort everywhere, with [about 97% solved](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

### 57. Try a smaller or newer model
Test it on 20 or 30 of your own real requests first.

**Saves:** on a hard science quiz, Haiku 5.5 cost about a twentieth of Opus 5.5 per right answer. It got 85% right, and [Opus got 91%](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

## Know your numbers

### 58. Count tokens before you send
Claude has a [free counting endpoint](https://platform.claude.com/docs/en/build-with-claude/token-counting). Use the counter of the model you will call. Claude 4.7 and later count about 30% more tokens for the same text than older Claude models.

**Saves:** no surprise bills.

### 59. Set a spending limit
Do it on day one, in the billing settings. Use a separate key for each project, so you can see which one is growing.

**Saves:** you from a loop that runs all night. This one is our opinion.

---

**Read next:** [What cached text is](../help/what-is-a-token.md#what-is-cached-text) · [Token saving myths](../help/myths.md)
