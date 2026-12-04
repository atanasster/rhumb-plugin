# Goals

<!-- Written from packages/contracts/src/goals.ts by the build: edit that file, not this one. -->

The goals a choice depends on. Each has one question; ask it only when nothing earlier answers it, and send the answer as the fixed values shown, never as the user's words.

## Rules for asking

- Ask only the goals the next call depends on, one at a time, and at most five in a planning session; state the rest as assumptions when showing the answer.
- Look first: the plan or spec already written, then the repository (dependency, environment variable and config file names, never values), then the conversation. Ask the user only what none of these answers.
- Use the harness's structured question tool when it has one; otherwise ask a numbered question in chat, with the default first.
- A project-wide answer for cost and depth stands until the user overrides it for a feature.
- Never invent a goal the user did not state, and never send what they said in their own words: goals travel only as the fixed values each goal lists.

## `cost`

How much a call, or a user, may cost.

Sent as `optimize`, `max_price`, `budget` and `calls_per_user_month` on `resolve`, `plan`, `stack` and `estimate`. On `stack`, the app's goals go by their own names at the top (`data_kind`, `users_in`, `scale`, `clients`), a model's parameters in `model.constraints` and providers in `model.providers`; infrastructure vendors are `infra.vendors`. On `estimate`, a model's parameters go as strings in `model.constraints` and providers in `model.providers`; `data_kind` is sent as the `needs` it stands for, and a month is the loop's own (`loop.tasks_per_month`), never `calls_per_user_month`.

**What should this feature optimize for?**

1. Value: the best for its price (default) → `optimize=value`
2. Lowest cost that is still good → `optimize=cost`
3. Best quality, whatever it costs → `optimize=quality`
4. A cap per call, stated → `max_price=<usd>`

**Do you know roughly how often one user will use this in a month?**

1. Not yet: price one call (default)
2. A number, stated → `calls_per_user_month=<calls>`

## `depth`

How much quality or reasoning a feature needs.

Sent as `optimize`, `quality_margin`, `min_quality`, `budget`, `shape` and `needs` on `resolve` and `plan`.

**How hard is the work this feature does?**

1. Routine: a fast model does it (default) → `budget=cheap`
2. Mixed: try a cheap model first and escalate → `shape=escalation`
3. Hard: needs a model that reasons → `needs=reasoning`

## `maker_origin`

Where a model's maker may be based.

Sent as `origin` and `origin_strict` on `resolve`, `plan`, `stack` and `estimate`. On `stack`, the app's goals go by their own names at the top (`data_kind`, `users_in`, `scale`, `clients`), a model's parameters in `model.constraints` and providers in `model.providers`; infrastructure vendors are `infra.vendors`. On `estimate`, a model's parameters go as strings in `model.constraints` and providers in `model.providers`; `data_kind` is sent as the `needs` it stands for, and a month is the loop's own (`loop.tasks_per_month`), never `calls_per_user_month`.

**Any limit on where a model's maker is based?**

1. No limit (default)
2. EU only → `origin=eu`
3. US only → `origin=us`
4. Not China → `origin=not:cn`

## `users_in`

Where the app's users are.

Sent as `users_in` on `stack` and `platform`. On `stack`, the app's goals go by their own names at the top (`data_kind`, `users_in`, `scale`, `clients`), a model's parameters in `model.constraints` and providers in `model.providers`; infrastructure vendors are `infra.vendors`. On `platform`, a goal is sent by its own name (`data_kind`, `data_region`, `users_in`, `scale`, `clients`, `accounts`) with the values that call lists, and the model providers as `providers`; `needs`, `regions` and `infra.vendors` are not its parameters.

Recorded with the answer and listed as assumed when left out; no rule reads it yet, so it never changes an answer and is never asked.

**Where will your users be?**

1. Worldwide (default) → `users_in=worldwide`
2. EU included → `users_in=eu`
3. US only → `users_in=us`
4. Other, stated by region

## `data_region`

Where data may be processed and stored.

Sent as `regions` on `resolve`, `plan` and `platform`. On `platform`, a goal is sent by its own name (`data_kind`, `data_region`, `users_in`, `scale`, `clients`, `accounts`) with the values that call lists, and the model providers as `providers`; `needs`, `regions` and `infra.vendors` are not its parameters.

A region filters only when at least half the offerings on the providers named state where they are served; below that the answer warns `region_not_filtered` and removes nothing.

**Must data stay in a region?**

1. No (default)
2. EU → `regions=eu`
3. US → `regions=us`
4. Other, stated → `regions=<region>`

## `languages`

The languages users write in.

Sent as `languages` on `resolve` and `plan`.

A language other than English puts the non-English quality signal first for a purpose that lists it; an answer not compared on it warns `language_signal_unavailable`.

**Which languages will users write in?**

1. English only (default) → `languages=en`
2. Several, stated → `languages=<codes>`

## `data_kind`

Whether the app handles health, financial or children's data, or serves a covered entity.

Sent as `needs` and `data_kind` on `resolve`, `plan`, `stack`, `platform` and `estimate`. On `stack`, the app's goals go by their own names at the top (`data_kind`, `users_in`, `scale`, `clients`), a model's parameters in `model.constraints` and providers in `model.providers`; infrastructure vendors are `infra.vendors`. On `platform`, a goal is sent by its own name (`data_kind`, `data_region`, `users_in`, `scale`, `clients`, `accounts`) with the values that call lists, and the model providers as `providers`; `needs`, `regions` and `infra.vendors` are not its parameters. On `estimate`, a model's parameters go as strings in `model.constraints` and providers in `model.providers`; `data_kind` is sent as the `needs` it stands for, and a month is the loop's own (`loop.tasks_per_month`), never `calls_per_user_month`.

**What kind of personal data does it handle?**

1. None sensitive (default)
2. Health or fitness → `needs=zdr,no_training`
3. Financial → `needs=zdr,no_training`
4. For a healthcare provider or insurer (HIPAA) → `needs=zdr,no_training`

## `speed`

How fast an answer must start.

Sent as nothing yet.

Rhumb keeps no latency data, so it is never asked: say so when speed comes up.

## `scale`

Prototype, launch, or a stated number of users.

Sent as `scale` on `stack` and `platform`. On `stack`, the app's goals go by their own names at the top (`data_kind`, `users_in`, `scale`, `clients`), a model's parameters in `model.constraints` and providers in `model.providers`; infrastructure vendors are `infra.vendors`. On `platform`, a goal is sent by its own name (`data_kind`, `data_region`, `users_in`, `scale`, `clients`, `accounts`) with the values that call lists, and the model providers as `providers`; `needs`, `regions` and `infra.vendors` are not its parameters.

**What stage is this?**

1. Prototype for yourself (default) → `scale=prototype`
2. Launching to the public → `scale=launch`
3. Already live, with a user count stated → `scale=live`

## `accounts`

The model providers, infrastructure vendors and platforms already held.

Sent as `providers`, `infra.vendors` and `accounts` on `resolve`, `plan`, `stack`, `platform` and `estimate`. On `stack`, the app's goals go by their own names at the top (`data_kind`, `users_in`, `scale`, `clients`), a model's parameters in `model.constraints` and providers in `model.providers`; infrastructure vendors are `infra.vendors`. On `platform`, a goal is sent by its own name (`data_kind`, `data_region`, `users_in`, `scale`, `clients`, `accounts`) with the values that call lists, and the model providers as `providers`; `needs`, `regions` and `infra.vendors` are not its parameters. On `estimate`, a model's parameters go as strings in `model.constraints` and providers in `model.providers`; `data_kind` is sent as the `needs` it stands for, and a month is the loop's own (`loop.tasks_per_month`), never `calls_per_user_month`.

**Which of these do you already have an account with? (found in the repository, shown for correction)**

1. These, as found (default)
2. These, corrected

## `clients`

Where it runs for the user: iOS, Android, web, desktop or server only.

Sent as `clients` on `stack` and `platform`. On `stack`, the app's goals go by their own names at the top (`data_kind`, `users_in`, `scale`, `clients`), a model's parameters in `model.constraints` and providers in `model.providers`; infrastructure vendors are `infra.vendors`. On `platform`, a goal is sent by its own name (`data_kind`, `data_region`, `users_in`, `scale`, `clients`, `accounts`) with the values that call lists, and the model providers as `providers`; `needs`, `regions` and `infra.vendors` are not its parameters.

**Where does it run for the user?**

1. Web (default) → `clients=web`
2. iOS → `clients=ios`
3. Android → `clients=android`
4. Several → `clients=<list>`
