# Checking what an agent already uses

Use `check` when the user asks whether anything in an agent they already ship is retiring, redirected, closed to new accounts, repriced, or has changed on a server's side.

## What to send

- **`models`**: each model the agent calls, as the provider and the id it sends that provider (`{ "provider": "openai", "model": "gpt-5-mini" }`). The catalog's own id or an alias also works.
- **`servers`**: each server in its MCP config, by one of:
  - `name`: its MCP Registry name, when the config says it;
  - `url`: its remote address, as origin and path only. Drop the query string, any credentials in the address and any path segment that is a key;
  - `package`: `{ "registry": "npm" | "pypi", "identifier": "<name>" }`, the package's name with no version.

## Never send

A server's `env`, `headers` or `args` values. They hold keys and tokens, and nothing in them is needed: the request refuses fields it does not know.

## Showing the answer

- Each model with its `notes` in order, each with its date: retired, retires on a day, redirected, closed to new accounts, leaving, deprecated, an end a catalog claims, a new price ahead, a preview. A model with no notes has nothing ahead recorded on `checked_on`; say exactly that.
- Each server with how it was found (`matched_by`), the systems it is for, and its `notes`: not listed, not first-party with the owner's own option, deprecated, a vulnerability with its id, a remote not answering since a day, a pattern flag (a reason to read its tools, not a finding).
- Each server's `log`: what changed about it in the last 30 days, newest first.
- Never call a server safe or a model fine. A server with no notes has nothing recorded against it on that day.
- Offer the `/architect` page or a `stack` call to replace what is ending, and say the user can watch a stack there to be emailed when it changes.
