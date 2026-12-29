# Token saving tips that do not work: 8 myths

[← Back to the start](../README.md)

### "Short answers are always better"
Not always. Giskard tested GPT-4o, Mistral Large and Claude 3.7 Sonnet and found [more wrong facts](https://techcrunch.com/2025/05/08/asking-chatbots-for-short-answers-can-increase-hallucinations-study-finds/) when they were told to be brief. Those are older models. In Anthropic's 2026 test, a shorter format [did not lower accuracy](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

**Do this:** ask for a short format on simple tasks. For facts that matter, leave room to explain.

### "Talk like a caveman to save tokens"
Dropping small words from your question saves a few tokens. Old chats, files and thinking use far more. We found no good measurement of this trick.

**Do this:** write one clear sentence. A wrong guess costs more than ten extra words.

### "The cheapest model is the cheapest choice"
Only if it gets the job done. Failed tries, repeats and your own time all count.

**Do this:** compare the cost of a finished task.

### "A long AGENTS.md or CLAUDE.md saves tokens"
People hope it stops the AI from exploring. One study found that such files raised cost by [over 20% on average](https://arxiv.org/abs/2602.11988).

**Do this:** keep only what the AI cannot find in the code.

### "Subagents save tokens"
They keep your main chat small. The total often goes up, because each one [sends its own requests](https://code.claude.com/docs/en/best-practices). The exception is very large work: Anthropic saw [about a third less cost](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) when a cheaper model did the parts.

**Do this:** use them for noisy or very large jobs.

### "Compact as often as you can"
Each time, the AI reads the chat and writes a summary. Details can get lost too.

**Do this:** compact at a natural break. Clear when the task is done.

### "I should delete my old chats"
Closed chats are not sent with new messages. If you use memory or chat search, parts may be looked up. Deleting is a privacy choice, and it does not raise your limit.

### "Bigger context windows solved this"
You can now fit more, and you still pay for all of it. A 1 million token window lets a chat get bigger. It does not make it cheaper.

---

**Read next:** [Rules to copy](rules-to-copy.md) · [The 10 quick wins](../README.md#10-quick-ways-to-save-ai-tokens)
