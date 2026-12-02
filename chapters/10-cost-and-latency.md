# 10 · Cost and latency

An agent that gets the right answer for too much money, or too slowly, doesn't ship. Cost and latency are product requirements. Budget them up front, like accuracy, and test against them on every change ([06](06-evals.md)).

## Where the time and money go

For most agents, three things dominate:

| Driver | Why it grows | What to watch |
|---|---|---|
| **Steps** | Every loop iteration is another model call, with the whole context sent again. | Steps per run, and their spread. A long tail usually means the agent is lost. |
| **Context size** | Input tokens are billed on every call, and big tool results stay in the history. | Input tokens per step, and the largest tool result per run. |
| **Output length** | Output tokens are slower and pricier than input. | Output tokens per call, especially "thinking out loud" text nobody reads. |

Tool latency matters too: a slow API called five times sequentially costs more wall-clock time than the model does.

## Levers, in the order I reach for them

1. **Fewer steps.** Replace the parts of the loop whose path is known with fixed code ([01](01-workflows-vs-agents.md)). Give tools that answer a whole question (`get_service_health`) rather than tools that need chaining (`list_metrics`, then `get_metric` ×10).
2. **Smaller tool results.** Summarise and paginate in the tool, not in the model ([04](04-context-and-memory.md)). Returning "p95 jumped from 170 to 2,336 ms at 09:15" beats returning 7,200 raw samples.
3. **Prompt caching.** Keep the stable part of the prompt (system prompt, tool definitions, reference documents) at the start and unchanged between calls, so the provider can reuse it. Put anything that varies per request after it.
4. **The right model per step.** Route easy, high-volume steps (classification, extraction, routing) to a small fast model, and keep the large model for planning and the final answer. Check with evals that the small model really holds up.
5. **Parallel tool calls.** When the next few calls don't depend on each other, run them at once.
6. **Batch what isn't interactive.** Nightly summaries, backfills and eval runs can use batch APIs, which trade speed for a lower price.
7. **Stream the answer.** Streaming doesn't reduce total time, but showing the first words quickly changes how fast the system feels.

## Set budgets, then enforce them in code

- A **hard step limit** and a **wall-clock timeout** per run.
- A **token or currency budget** per run, checked before each model call. When it runs out, the agent stops and reports what it found so far, instead of failing silently ([07](07-guardrails-and-security.md)).
- A **per-user or per-tenant rate limit**, so one noisy caller can't spend everyone's budget.

Prompts can ask for brevity, but only the runtime can guarantee a limit.

## Measure it

Log, per run: steps, input and output tokens per call, cached tokens, tool latency, total latency and estimated cost. Then:

- Track the **median and p95** of each, not just the average. A few runaway runs often cost more than all the normal ones.
- Put **cost and step assertions in your evals** ("solves the incident in ≤ 8 steps"), so a prompt change that triples the cost fails CI, even when the answer is still right.
- Alert on sudden changes after model or prompt upgrades.

## Sources

- Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents): prefer simple workflows, and add agent autonomy only where it pays for its cost and latency.
- Anthropic docs, [Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching): how to structure prompts so the stable prefix is reused.
- [agent-evals](https://github.com/AmeesAnsari/agent-evals): budget checks (steps, tokens, time) next to output and trajectory checks.

## Try it

Pick one agent and log steps and tokens for 50 real runs. Sort by cost and read the five most expensive transcripts. Usually one fix, a tool that returns too much or a loop that doesn't stop, cuts the bill by more than any model change.
