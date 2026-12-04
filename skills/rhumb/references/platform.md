# Where an app's agent runs

`platform` (`POST /v1/platform`) answers where the part of an app that runs its agent should be deployed. It reads no prompt and calls no model. Call it once, when the plan reaches deployment, after the `resolve` calls that settle the model providers.

## What to send

- `requires`: what the app needs of a host, from the plan you wrote: `baa`, `gpu`, `private_network`, `edge`, `long_running`, `websockets`, `scheduled_jobs`, `large_uploads`.
- `longest_turn_seconds` when a turn may take minutes, and `largest_upload_mb` when a request carries a file. Either number alone adds its requirement.
- The goals you have: `data_kind` (`hipaa` adds `baa`), `data_region`, `scale`, `clients`, and `accounts`: the platforms (`gcp`, `aws`, `azure`, `cloudflare`), products or vendors the user already holds an account with, found in the repository's config the way providers are. Names only.
- `providers`: the model providers you sent to `resolve`. A platform that hosts one (Vertex, Bedrock, Azure OpenAI) is warranted.

## What comes back

- `kind: "major"`: a platform is warranted, with `because` saying why (a requirement no runtime meets, a provider it hosts, an account held). Call `stack` next with its `system` among the systems, for its command-line tool, server and skills.
- `kind: "generic"`: any host meeting `host_must` will do. `hosts` lists the runtimes that meet it, priced for a stated reference job at listed rates (`job`), which is not the user's usage.
- `chosen`: present only when the rules settle it: the one platform warranted, the one held among several, or among the hosts named in `accounts`. Otherwise the choice is the user's. Do not make it for them, and do not call a host best or cheapest overall.
- `ruled_out`: each host whose own page prints a limit the need passes, with `fact.quote` and `fact.url`. Show the quote.
- `not_stated`: requirements a host's pages say nothing about. That host is neither ruled in nor out on them; say so.
- `warnings`: show every one. `upload_by_signed_url` means the file goes from the app straight to storage at a signed address. `apple_ai_disclosure` means the iOS app must say where personal data goes to a hosted model and ask first.
- `assumed` and `ask`, as on every answer: put an `ask` question to the user only when its alternatives differ.

## What it does not answer

Databases, queues, CDNs, team tooling and team size are not compared. A number a major platform's page prints is one service's (Lambda's, Cloud Run's), so a platform is never ruled out by it. When the user wants your view on anything outside this, give it as your own.

Every fact is at https://rhumbdata.com/infra/platforms and on each runtime's page, with its quote, its page and the day it was read; how the answer is made is at https://rhumbdata.com/docs/concepts/platform.
