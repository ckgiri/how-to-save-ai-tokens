# How to save tokens in Claude Code: 19 tips

[← Back to the start](../README.md)

Start by typing `/usage`. On a paid plan it shows what used your limit and suggests changes. Then type `/context` to see what fills the current chat.

## Keep the chat small

### 1. Type `/clear` between tasks
Old work is sent again with every message until you clear it. Want to come back later? In the terminal, `/clear login-fix` saves the chat under that name, and `/resume` opens it again.

**Saves:** no number published. Anthropic lists it among the [habits with the highest impact](https://code.claude.com/docs/en/costs).

### 2. Use `/compact` at a natural break
Run it when one part is done and you still need the history. You can say what to keep: `/compact keep the test results and the API changes`.

**Saves:** later messages carry a short summary. The summary itself costs tokens, and [costs most after a long break](https://code.claude.com/docs/en/prompt-caching).

### 3. Compact before a break, not after
On a subscription the main chat stays cached for about one hour. With an API key it is five minutes. After that, the next message is read again at full price.

**Saves:** you avoid one full-price read of the whole chat. [Source](https://code.claude.com/docs/en/prompt-caching)

### 4. Go back with `/rewind` when a path fails
Rewinding removes the failed attempt from the chat. Explaining the mistake leaves it there, and it is sent every time.

**Saves:** no number published. The earlier part of the chat is [still cached](https://code.claude.com/docs/en/prompt-caching), so going back is cheap.

### 5. After two failed corrections, start again
A third correction joins a chat that already holds two bad attempts. Use `/clear` and write one better prompt with what you learned.

**Saves:** no number published. [Anthropic's advice](https://code.claude.com/docs/en/best-practices).

### 6. Ask side questions with `/btw`
It answers a quick question without adding it to the chat history.

**Saves:** the question and answer are [not sent again](https://code.claude.com/docs/en/best-practices).

## Ask in a better way

### 7. Name the file and the problem
"Improve this codebase" makes Claude read widely. "Add input checks to the login function in auth.ts" does not.

**Saves:** fewer files read. [Source](https://code.claude.com/docs/en/costs)

### 8. Plan first for big changes
Use plan mode, read the plan, then let it build. Fixing a plan is cheaper than fixing code.

**Saves:** avoids paying twice for the same work. [Source](https://code.claude.com/docs/en/costs)

### 9. Press Esc when it goes the wrong way
Watch the first minute. Esc stops the work and keeps the chat, so you can point it in the right direction.

**Saves:** all the work it would have done. [Source](https://code.claude.com/docs/en/best-practices)

### 10. Give it a way to check itself
Tell it which test to run, or what the result should look like. It can then find its own mistakes before you do.

**Saves:** fewer repair rounds. [Source](https://code.claude.com/docs/en/costs)

## Load less at the start

### 11. Keep CLAUDE.md under 200 lines
It is loaded in every session. Keep only what Claude cannot see in the code: special commands, odd rules, things you had to correct twice.

**Saves:** those lines leave every session. The 200 line goal is [Anthropic's](https://code.claude.com/docs/en/costs).

### 12. Move long instructions into skills
A release checklist does not need to be there while you fix a small bug. A skill loads its full text only when it is used.

**Saves:** only the name and short description stay loaded. [Source](https://code.claude.com/docs/en/best-practices)

### 13. Turn off MCP servers you do not use
Type `/mcp` to see them. Claude Code already loads most tool details only when needed, so the gain is smaller than it used to be.

**Saves:** the tool names and server instructions. Command line tools such as `gh` [add no tool list at all](https://code.claude.com/docs/en/costs).

## Use the right power

### 14. Pick the model for the job
Anthropic suggests Opus for most coding, and Sonnet for lighter tasks. On the API, Sonnet 5.6 costs [half the price](https://platform.claude.com/docs/en/about-claude/pricing) of Opus 5.6.

**Saves:** up to half on easy work, if Sonnet gets it right the first time.

### 15. Choose model and effort at the start
Each model has its own cache. If you switch in the middle, the next message reads the whole chat at full price. On the newest models, changing effort [usually keeps the cache](https://code.claude.com/docs/en/prompt-caching).

**Saves:** one full read of the chat for each switch you avoid.

### 16. Lower the effort for simple tasks
Type `/effort low` for small edits. Thinking is charged as output, which costs five times as much as input on current Claude models.

**Saves:** in Anthropic's coding test, low effort cost $0.11 a task and medium $0.21. Solved tasks [fell from 92.8% to 87.4%](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

## Watch what runs in the background

### 17. Be careful with subagents and agent teams
A subagent keeps noisy output out of your main chat, but it uses its own tokens. Teams in plan mode use [about 7 times as many](https://code.claude.com/docs/en/costs) as a normal session.

**Saves:** ask for a short summary back, and use `model: haiku` for simple searching.

### 18. Stop loops you no longer need
A `/loop` keeps running while you are away. Each run sends the full chat.

**Saves:** everything those runs would use. [Source](https://code.claude.com/docs/en/costs)

### 19. Filter long logs before Claude reads them
Ask for the lines with errors, or the last 100 lines of a test run.

**Saves:** Anthropic's example goes from [tens of thousands of tokens to hundreds](https://code.claude.com/docs/en/costs).

---

**Read next:** [Rules for your CLAUDE.md](../help/rules-to-copy.md) · [Why your limit runs out](../help/limit-runs-out.md)
