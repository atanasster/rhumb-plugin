# An agent's loop, priced

`estimate` (`POST /v1/estimate`) answers what an agent's loop of model calls costs on one model. It reads no prompt and calls no model. Call it once, after the `resolve` or `stack` call that settles the model providers and the `stack` call that settles the systems.

It prices the loop you state. It does not predict how many steps an agent will take: nobody can from a description. Say this to the user when you show a figure.

## What to send

- `model.providers`, and `resolve`'s parameters as strings in `model.constraints`: the same ones that agent's `resolve` or `stack` call sent, since the model is chosen again here. Not `providers`; not `shape`, `strategy`, `roles`, `length`, `synthesis`, `origin_mix` or `providers_distinct`, since an estimate prices one model's loop; and not `calls_per_user_month`, since a month is the loop's own. For a ladder or a team, call it once a model and blend the figures with a share only the user has.
- `loop.steps`: model calls in one task. The user's measurement, or leave it out and name `loop.reference`: `support-exchange`, `research-task` or `coding-task`. A reference loop is an example to price, never what agents typically do; `from_reference` in the answer lists the numbers that came from it.
- `loop.system_tokens`, `loop.first_input_tokens`, `loop.step_growth_tokens` (what a step adds besides the model's own words: tool results, the next message) and `loop.output_tokens_per_step`. The step's output is sent again on later turns and is added for you.
- `loop.tool_schema_tokens`: the tool definitions sent on every call. Three ways to the number, best first: the sum of `schema_tokens` over the servers a `stack` answer chose (a command-line choice loads none); the provider's own token counter over the agent's real tool list; a guess, which the answer cannot tell from a measurement and repeats back as stated. Left out with no reference loop named, the loop is priced with none and a warning says so; a reference loop brings its own.
- `loop.long_steps` and `loop.max_steps`: a long task, and the loop's cap. Each adds a figure.
- `loop.cache`: `off`, `5m` or `1h`. Left out, both bounds are given at the 5-minute write rate.
- When they apply: `reasoning_tokens_per_step` and `reasoning_kept`, `retry_rate`, `seconds_per_step`, `prefix_shared_across_tasks`, `compact_at_tokens`.
- A volume, only if the user stated one: `tasks_per_month`, or `users` with `tasks_per_user_month`. A month is never priced on a guessed volume.

## What comes back

- `model`: the model the loop was priced on. Show it.
- `stated`: one task, as two bounds. `cached` is every turn reading what the turn before sent from the cache; `uncached` is nothing cached. With a working cache the bill lies between them, depending on how often turns arrive inside the cache's life; a turn that misses is billed as a write, which can cost more than plain input, and `cache_expires_between_turns` says when every turn does. Show both, each with its `sum`. With the cache off, or no cached rate sold, there is only `uncached`.
- `long`: the same at `long_steps`. `ceiling`: `max_steps` turns at the price's highest rate, nothing cached unless it carries `cached: true` (the cached way comes to more: a cache that only writes, or a loop too short for its reads to pay for its writes). It is what one runaway task costs with no other brake: exposure, not an expectation.
- `turns`: the first turn, the last and each a rule fired on. `breakdown`: whose tokens the stated figure is the cost of, tool definitions sent again on every turn among them.
- `warnings`, each with its turn where it has one: `tier_crossed` (a long-prompt price tier bills the whole request from that turn), `context_exceeded` (a longer figure stops at the model's window), `cache_unpriced`, `cache_below_minimum`, `cache_expires_between_turns`, `cache_write_unpriced`, `no_tool_definitions`, `no_cap_stated`, `compaction_not_priced`. Show every one.
- `monthly`: only with a stated volume. `evals`: only with `loop.evals` (`cases`, `runs`), the stated figure times cases × runs. Where `stated` has `reasoning_kept`, so does each of these. `review`: only with `loop.review` (`share` of tasks a person reviews, `minutes` a review, `usd_per_hour` as a string) and a volume; a month's hours of review and their cost at the user's own rate. Ask the user for all three, never supply one, and show it apart from the model's figures: it is not added to them. `retires_on`: the date by which the model must be replaced, when the provider has given one.
- `assumptions`, and `assumed` and `ask` as on every answer. An `ask` alternative carries what the loop costs on the model it would choose.
- `next.longest_task_seconds`, when `seconds_per_step` and `max_steps` are stated: send it to `platform` as `longest_turn_seconds`.
- `share_url`: the website's form with the loop filled in, for the user to open and change. It is left out when the form could not show the same loop: with anything in `model.constraints`, with `users` and `tasks_per_user_month`, with `evals` or with `review`.

## When it refuses

A 422, not counted. `context_exceeded`: the stated steps outgrow the model's window. It names the turn, the turns that fit and what they cost, which is a cost of the failure and not an estimate. Offer the three ways out and let the user choose: fewer steps, `compact_at_tokens`, or a larger window (`min_context` in `model.constraints`). `no_candidate` is `resolve`'s own. `not_token_billed`: the model chosen has no token price for input and output.

## What it does not answer

What the agent costs to build, how many steps it will take, how fast a model answers, and what a ladder or a team costs in one call. Hours and rates are the user's: the website's worksheet at https://rhumbdata.com/estimate counts what there is to build and leaves the hours empty.

A fee for a tool the provider runs itself (its web search, its code execution) is in no figure, and `assumptions` says so: add it from the provider's own price if the agent uses one. The tool weights `stack` gives are `o200k_base` counts, exact for OpenAI's models and an approximation for others.

How each rule is applied is at https://rhumbdata.com/docs/concepts/estimation.
