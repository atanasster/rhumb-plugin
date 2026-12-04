# A planning session

You plan the app with the user; Rhumb answers the decisions it has dated facts for. One decision is one call, made when the plan reaches it, never in advance to fill a table.

## The order of calls

1. **The free lists, once.** `get_vocabulary`, `list_purposes` and `list_goals` name the providers, tasks, capabilities, purposes and goals a request may use. They cost nothing.
2. **Goals you can settle without asking.** Read the plan or spec you already wrote with the user, then the repository: SDK dependencies and environment variable names give the providers (`OPENAI_API_KEY`, `@anthropic-ai/sdk`), config files give the infrastructure vendors. Read names, never values. Then the conversation. `list_goals` lists each goal and what it is sent as.
3. **One `resolve` per feature that calls a model,** with the user's providers, a purpose or task, the needs the feature's code implies, and the goals that bear on it. A food-photo feature is one call, the chat coach another, the weekly summary a third.
4. **One `stack` per agent:** the coding agent's, while building, and the one the product runs, if it runs one. Each names its systems, where it runs and what it does.
5. **One `platform` when the plan reaches where the product's agent runs,** with what it requires of a host and the goals you have. A `major` answer names a platform's `system` for that agent's `stack`; a `generic` one says what any host must meet.
6. **One `estimate` once an agent's providers and systems are settled,** when the user asks what the agent will cost to run. It chooses the model again, so send the same providers and constraints as that agent's `resolve` or `stack` call, then the loop: its steps and what each adds, with the tool definitions' weight, which is the sum of the schema tokens the `stack` answer gives for the servers it chose. It prices the loop stated and predicts nothing; with no measured steps, name a reference loop and tell the user it is an example.
7. **Ask only when an answer depends on a goal nothing answered,** one question at a time, at most five in the whole session. A cost or depth answer given for the project stands for every feature until the user overrides it for one.

A session for an app with four model features and two agents is about eight calls. The Free plan allows ten a minute: make the calls one after another, and on a 429 wait the seconds the answer names before the next.

## Showing an answer

- Show each answer as the decision it settles, beside the plan's own step: the model and its price, or the systems and their choices, with the reason.
- Say which goals were assumed and the value used, so the user can correct one: an answer's `assumed` lists those the request left out, and a goal you stated for them is an assumption until they confirm it.
- When an answer's `ask` lists a goal, put its question to the user with what each value would give (another model and its price, or a refusal); a goal not in `ask` would not change the answer.
- Keep what Rhumb answered apart from your own view. Where Rhumb has nothing (a database or queue to use, how fast a model answers), say so and give your view as yours.
