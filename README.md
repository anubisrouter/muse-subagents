# Muse Sub-Agents

**Cheap sub-agents for Muse Code.** Hand off tests, reviews and busywork to sub-agents that cost up to 70% less than doing it in Muse, or $0 with free models.

**English** · [Português](README.pt-BR.md) · [Español](README.es.md) · [עברית](README.he.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

```
https://api.anubisrouter.com/mcp
```

Muse stays the lead: it plans, decides and integrates. The sub-agents do the repetitive work, up to 10 of them at a time. They run on [Anubis Router](https://anubisrouter.com) and connect to Muse over MCP. There is nothing to install, and this repository is only a guide.

---

## Why sub-agents

- **Cheaper.** A sub-agent on Claude Sonnet 5.5 costs $0.0225 per call, against $0.075 at the official price.
- **Parallel.** One request from Muse becomes up to 10 tasks running at the same time.
- **Your Muse limits last longer.** The main model only does the work that needs it.
- **A second brain.** Another model reviews Muse's code or gives a second opinion when it's stuck.
- **Free when you want.** 45 models cost $0 per call.

---

## Quick start

1. Create a free account at [anubisrouter.com/signup](https://anubisrouter.com/signup) and copy your API key (`anubis_...`).
2. Paste the block below into Muse Code.
3. Paste your key when Muse asks for it.

### Paste this into Muse

```text
Set up Anubis sub-agents for this project over MCP.

- URL: https://api.anubisrouter.com/mcp
- Transport: streamable HTTP
- Header: Authorization: Bearer <my Anubis API key>  (ask me for the key, don't guess it)
- Add it to ~/.config/muse/settings.json under "mcp_servers" as "anubis", with mode "optional".

After connecting, call list_models and get_balance to confirm it works.

From now on, work as the lead and use the sub-agents:
- Hand off self-contained work (tests, boilerplate, docs, translations, small refactors)
  with delegate_task, or delegate_batch for up to 10 independent tasks in parallel.
  Send all the code and context a sub-agent needs: it only sees what you send.
- Tier "fast" for simple tasks, "standard" by default, "max" only for the hardest problems.
- Run review_code on my diffs before I commit. Use ask_model when we're stuck on a bug.
- For low-stakes work, use free sub-agents (list_models with "free").
- Review every sub-agent result before applying it. Show spend with get_usage when I ask.
```

### Or configure it by hand

```json
// ~/.config/muse/settings.json
{
  "mcp_servers": {
    "anubis": {
      "transport": "streamable_http",
      "url": "https://api.anubisrouter.com/mcp",
      "headers": { "Authorization": "Bearer ${ANUBIS_API_KEY}" },
      "mode": "optional"
    }
  }
}
```

The same server also works in Claude Code, Cursor and any other MCP client.

---

## What your sub-agents can do

| Tool | What the sub-agent does |
|---|---|
| `delegate_task` | Takes one self-contained task and returns the result. Accepts images. |
| `delegate_batch` | Up to 10 sub-agents on independent tasks (4 running in parallel). |
| `review_code` | Reviews a diff and lists findings, most severe first. Accepts screenshots. |
| `ask_model` | Gives a second opinion on a bug or a design choice. Accepts images. |
| `compare_models` | 2 to 4 models answer the same question side by side. |
| `list_models` | Lists the tiers and every model your key can use, with prices. |
| `get_usage` | Shows what the sub-agents spent today and over the last 7 days. |
| `get_balance` | Shows your remaining credit. |

`delegate_task` and `ask_model` return a `thread_id`, so Muse can keep talking to the same sub-agent for up to 1 hour.

---

## Pick a sub-agent

| Tier | Default model | Per call | Official | You save |
|---|---|---|---|---|
| `fast` | DeepSeek V4 Flash | $0.00058 | $0.001 | 42% |
| `standard` | Claude Sonnet 5.5 | $0.0225 | $0.075 | 70% |
| `max` | Claude Opus 5.5 | $0.045 | $0.15 | 70% |

Instead of a tier, Muse can pass any model ID from the catalog of 160+ models. If a tier's default model is down, Anubis switches to the next one by itself. Failed calls are not billed.

### What it costs in practice

| Job | Tier | About |
|---|---|---|
| Unit tests for 10 files with `delegate_batch` | `fast` | under 1 cent |
| Review of a pull request before committing | `standard` | 2 cents |
| Second opinion from the strongest model on a hard bug | `max` | 5 cents |
| A full day of delegated work | mixed | $0.50 |

---

## Free sub-agents ($0)

45 models cost **$0 per call**. They are good for drafts, docs, simple tests, translations and summaries. Muse finds them with `list_models` and `"free"`, or you name one:

| Model ID | Good for |
|---|---|
| `qwen/qwen3-coder-plus` | Writing and refactoring code |
| `qwen/qwen3.8-max-preview` | General reasoning |
| `qwen/qwen3.6-plus` | Everyday tasks |
| `nvidia/nemotron-3-ultra-550b-a55b` | Long, hard reasoning |
| `nvidia/nemotron-3.5-super-vl` | Tasks with images |
| `google/gemma-4-31b-it` | Quick general answers |
| `cohere/north-mini-code` | Small code tasks |
| `cohere/command-a-reasoning` | Analysis and planning |

```text
Use delegate_batch with model "qwen/qwen3-coder-plus" to write docstrings for these 6 files.
```

Free models cost nothing, but the account needs a positive balance to make calls, so a small top-up lasts a long time. The current list is at [anubisrouter.com/models](https://anubisrouter.com/models).

---

## Sub-agents without refusals

For security research, red teaming and other work where mainstream models refuse, use an abliterated model, which has its refusals removed. Recommended: `deepseek/deepseek-v4.1-flash-1017-abliterated`, at $0.20 / $0.80 per 1M tokens (official $0.30 / $1.20). Pass it as `model` to any tool.

---

## Spend stays under control

- **Prepaid credit.** There is no subscription. You spend only what you top up.
- **A spend cap per key.** Create a key just for Muse and give it a limit.
- **Low balance warning.** The tools tell Muse when your credit is running low.
- **`get_usage`.** See spend by tool and tier at any time.
- **Failed calls are free.**

---

## Prompts to try

```text
Split the migration of these 8 components into independent tasks and give them
to sub-agents with delegate_batch on tier "fast". Then review and integrate.
```

```text
Before I commit, have a sub-agent run review_code on the current diff, focus "security".
```

```text
We're stuck on this race condition. Ask the "max" tier with ask_model for a second opinion
and compare it with your own view.
```

```text
Use compare_models to ask 3 models which of these two database schemas scales better.
```

```text
How much did the sub-agents cost today? Use get_usage and get_balance.
```

---

## FAQ

**Does this replace Muse?**
No. Muse is the lead. The sub-agents are cheaper hands for work that doesn't need the main model.

**Do sub-agents see my repository?**
No. They see only what Muse sends in each call.

**Which clients does it work with?**
Any MCP client that supports streamable HTTP: Muse Code, Claude Code, Cursor, Windsurf, VS Code and others.

**Is there a file for agents?**
Yes. [AGENTS.md](AGENTS.md) has the instructions written for Muse itself. Send Muse the link and it knows what to do.

---

## Links

[Muse page](https://anubisrouter.com/muse) · [Sign up](https://anubisrouter.com/signup) · [Models and prices](https://anubisrouter.com/models) · [Articles](https://anubisrouter.com/articles) · [X @anubisrouter](https://x.com/anubisrouter)

---

<sub>Muse and Muse Code are trademarks of Meta Platforms, Inc. Anubis Router is an independent service and is not affiliated with or endorsed by Meta. Prices were checked in December 2026 and may change. The current prices are at anubisrouter.com/models.</sub>
