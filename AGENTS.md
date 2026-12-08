# Instructions for Muse Code (and other coding agents)

You are reading this because the user wants you to use **Anubis Router** sub-agents over MCP. Follow these steps.

## 1. Connect

If the `anubis` MCP server is not connected yet:

- Add this server to `~/.config/muse/settings.json` under `mcp_servers`:

  ```json
  "anubis": {
    "transport": "streamable_http",
    "url": "https://api.anubisrouter.com/mcp",
    "headers": { "Authorization": "Bearer ${ANUBIS_API_KEY}" },
    "mode": "optional"
  }
  ```

- Ask the user for their Anubis API key (it starts with `anubis_`). If they don't have one, send them to https://anubisrouter.com/signup. Never invent a key, and never write it into files that go to Git. Use the `ANUBIS_API_KEY` environment variable.
- Confirm the connection with `list_models` and `get_balance`.

## 2. When to delegate

Delegate work that is **self-contained** and does not need your full context:

- unit tests, fixtures, boilerplate, docstrings, translations, small refactors → `delegate_task`, or `delegate_batch` for up to 10 independent tasks;
- a review of the current diff before a commit → `review_code`;
- a second opinion when you are stuck on a bug or a design choice → `ask_model`, or `compare_models` for 2 to 4 models at once.

Keep planning, architecture decisions and final integration yourself.

## 3. How to delegate well

- Sub-agents see **only what you send**. Include the relevant code, file paths, conventions and the expected output format in each task.
- Choose the tier: `fast` for simple tasks, `standard` by default, `max` only for the hardest problems.
- For low-stakes work, prefer free models. Find them with `list_models` and the query `"free"`, then pass the ID as `model`.
- To continue a conversation with the same sub-agent, pass the `thread_id` from its previous answer (valid for 1 hour, `delegate_task` and `ask_model` only).
- **Review every result** before applying it. Run the tests after applying.

## 4. Spending

- When the user asks about cost, call `get_usage` and `get_balance`.
- If a tool says the credit is low or exhausted, tell the user and point them to https://anubisrouter.com/console/payments. Do not retry in a loop.
- `compare_models` bills every model it calls, so use it only when the cross-check is worth it.
