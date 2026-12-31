---
name: usage-analyzer
description: Analyze Claude Code usage for a developer over a period - cost and token trends, week-over-week comparison, model mix, cache use, work-type breakdown, prompt quality, and cost spikes - and produce a report. Use when the user asks how much they are spending on Claude, wants a daily, weekly, or monthly usage or cost report, wants to compare usage before and after a change in habits or tooling, or wants to find what caused a cost spike. Triggers on "claude usage", "claude cost", "claude spend", "how much did I spend", "token usage this week", "usage report", "usage analysis", "cost spike", "cache savings", "ccusage report". Requires the ccusage and claude-spend CLIs and checks for them before doing anything else.
---

# Usage Analyzer

Report on Claude Code usage from local session data. Both tools read `~/.claude/projects/` on this machine; neither calls an API for usage data.

## 1. Preflight: required tools

**Check first. Ask before installing. Do not analyze until both tools answer.**

Run the checks:

```bash
command -v ccusage && ccusage --version
command -v claude-spend
curl -s -m 3 -o /dev/null -w '%{http_code}' http://localhost:3456/api/data
```

| Tool           | Needed for                                      | Install                       |
| -------------- | ----------------------------------------------- | ----------------------------- |
| `ccusage`      | Cost and tokens by day, week, model, session    | `npm install -g ccusage`      |
| `claude-spend` | Per-session prompts, queries, tools (port 3456) | `npm install -g claude-spend` |

- If either tool is missing, stop. List each missing tool with its install command and ask the user to install it, or to approve you running the install.
- Never install a tool without the user's approval in this conversation.
- If `claude-spend` is installed but the `curl` check is not `200`, ask the user to start it with `claude-spend --no-open`, or to approve you starting it in the background.
- If you started `claude-spend`, stop it when the report is done. Stop only the process you started.
- If the user declines `claude-spend`, offer a cost-only report (sections 2, 3 and 6) and say which sections are left out.
- Re-run the checks after any install. Continue only when they pass.

Both tools need Node.js. If `npm` is missing, say so and stop.

## 2. Set the period and timezone

- Ask for the period if the user did not give one. Default: this week against last week, Monday to Sunday.
- Use the user's IANA timezone. Read it from the system if they did not state one, and say which one you used.
- Pass it explicitly: `--timezone America/Chicago`. Do not shift dates by hand.
- Write dates as `YYYYMMDD`. Dashes are rejected.
- Run `ccusage daily --help` once if a flag is refused: flags differ between ccusage versions.

## 3. Collect cost data

```bash
ccusage daily --since <START> --until <END> --timezone <TZ> --breakdown --json
ccusage daily --since <PREV_START> --until <PREV_END> --timezone <TZ> --breakdown --json
ccusage weekly --timezone <TZ> --json
ccusage session --since <START> --until <END> --timezone <TZ> --json
```

Read from each `daily` row: `date`, `totalCost`, `totalTokens`, `inputTokens`, `outputTokens`, `cacheCreationTokens`, `cacheReadTokens`, and `modelBreakdowns[].{modelName,cost}`. Use `totals` for the period sum.

- Take every cost from ccusage output. Never compute cost from a remembered price list: prices and model names change.
- Compare the two periods with the same method and the same timezone.
- If the current period is partial, compare daily averages and label the total as partial.

## 4. Collect session detail

```bash
curl -s http://localhost:3456/api/data > "$TMPDIR/claude-spend.json"
```

Use `sessions[]`: `sessionId`, `project`, `date`, `firstPrompt`, `model`, `queryCount`, `cost`, `totalTokens`, and `queries[].{userPrompt,userTimestamp,assistantTimestamp,model,cost,totalTokens,tools}`.

- Treat the file as private: it holds the user's prompts. Keep it in the temp directory and delete it when the report is done.
- Quote a prompt in the report only when it explains a finding, and shorten it.

Assign cost to the period by query, not by session:

- Convert each query's `assistantTimestamp` (or `userTimestamp` if absent) to the user's timezone and count the query in the period it falls in.
- Never filter by the session's `date`: it is the start date, and a session that runs for days is then counted whole in the wrong period.
- Count a session in a period when at least one of its queries falls there, with only those queries' cost and tokens.

Separate automated sessions before counting or scoring:

- Mark a session automated when its first prompt starts with `<scheduled-task`, or when the same first prompt repeats across many sessions of one or two queries (memory observers, payload condensers, other hooks).
- Report automated sessions as one line: count and cost.
- Leave them out of sessions per day, queries per session, work types, and prompt scores.

Reconcile the two tools before trusting either:

- Compare period cost, total tokens, and cost per 1M tokens per model between ccusage and claude-spend.
- Expect a gap in either direction, and it can exceed 2x: the tools count tokens and price models differently.
- Use ccusage for every headline figure. Use claude-spend only for shares and ratios within its own data.
- Report the gap with both numbers. Say "cause not shown by the data" unless the per-model comparison shows it.
- Never scale, average, or adjust one tool's figures to match the other.

## 5. Classify and score sessions

Work type, from `firstPrompt` and `project`:

| Work type     | Signals                                              |
| ------------- | ---------------------------------------------------- |
| Feature       | "implement", "add", "build", a feature or page name  |
| Bug, incident | "fix", "error", "failing", "not working", "alert"    |
| Migration     | "migrate", "upgrade", "merge", "rebase"              |
| Refactor      | "refactor", "optimize", "clean up", "speed up"       |
| Ops, config   | "rotate", "credentials", "config", "deploy", "keys"  |
| Research      | "analyze", "investigate", "estimate", "understand"   |
| Documentation | "document", "write up", "readme", "wiki"             |
| Tooling       | "install", "configure", "plugin", "hook", "setup"    |
| Other         | None of the above. Do not force a fit.               |

Classify from the first substantive prompt, defined under prompt quality below. A branch name in a `/rename` command is a usable signal when nothing else is.

Value density per work type: `cost / (totalTokens / 1,000,000)`. Compare the same work type across periods; a jump in one type points at a runaway session or a costlier model.

Prompt quality, scored on the first substantive prompt:

- If `firstPrompt` is a slash command (`/rename ...`, `<command-name>` markup) or empty, use the first `queries[].userPrompt` that is the user's own sentence.
- If no such prompt exists, mark the session unscorable. Never score a command as a vague prompt.
- Report the share of period cost that sits in unscorable sessions.

| Score | Meaning                                              |
| ----- | ---------------------------------------------------- |
| 1     | Vague or empty: under five words, or a recovery line |
| 2     | Intent only: no context, no scope                    |
| 3     | Context or goal, not both                            |
| 4     | Context and goal                                     |
| 5     | Context, goal, and explicit scope or done-condition  |

- Score the prompt text, not the session's cost.
- Report mean score per period with the number of sessions scored, and the share of cost that came from score-1 sessions.
- State that scores are your judgment of one prompt per session.

## 6. Find anomalies

- Session cost above 10 times the period's mean session cost.
- Cost concentration: the share of period cost in the four costliest sessions. Flag it above 50%.
- Sessions whose queries span more than two calendar days.
- Sessions with a `queryCount` far above the period's median.
- A day whose cost is more than double the period's daily mean.
- A shift in model mix between periods: name the model and the cost it added or removed.
- Cache read share, `cacheReadTokens / (inputTokens + cacheCreationTokens + cacheReadTokens)`, dropping between periods.

For each anomaly, name the session or day, its cost, and the most likely cause from the data. Say "cause not shown by the data" when it is not.

## 7. Write the report

Lead with the answer to what the user asked. Then include only sections that have data:

1. Summary table: total cost, daily average, sessions per day, queries per session, mean prompt score, primary model, each for both periods with the change.
2. Cost trend by week.
3. Model mix and what changed.
4. Work-type breakdown with value density.
5. Anomalies, one line each.
6. Cache use.
7. Recommendations: at most five, each tied to a number above.

- Give every number with its period and its source tool.
- Call dollar figures estimates. They are API-equivalent costs from local logs, not an invoice, and a subscription plan is not billed this way.
- If a model in the data is newer than the installed ccusage release, say its pricing is unverified and give the installed version.
- Keep the report in chat unless the user asks for a file or a page.
- Ask where to publish before writing anywhere outside the conversation. Never assume a wiki space, page, or channel.

## 8. Check before delivering

- Both periods use the same timezone and method.
- Model costs sum to the daily totals.
- Work-type and automated costs sum to the claude-spend period total.
- claude-spend cost was assigned by query time, not session start date.
- No headline figure comes from claude-spend, and the gap between the tools is stated with both numbers.
- Unscorable and automated sessions are reported, not silently dropped.
- Partial periods are labelled partial.
- The temp file is deleted, and any `claude-spend` process you started is stopped.
- Every recommendation cites a figure from the report.
