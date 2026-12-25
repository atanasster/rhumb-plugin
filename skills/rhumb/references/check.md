# Checking what an agent already uses

Use `check` when the user asks whether anything in an agent they already ship is retiring, redirected, closed to new accounts, repriced, or has changed on a server's side.

## What to send

- **`models`**: each model the agent calls, as the provider and the id it sends that provider (`{ "provider": "openai", "model": "gpt-5-mini" }`). The catalog's own id or an alias also works, and an OpenAI fine-tune (`ft:<base>:…`) is looked up as its base model.
- **`servers`**: each server in its MCP config, by one of:
  - `name`: its MCP Registry name, when the config says it;
  - `url`: its remote address, as origin and path only. Drop the query string, any credentials in the address and any path segment that is a key;
  - `package`: for a server run from a package, its `registry` (the tool's schema lists the values it takes) and its `identifier`, the package's name with no version.

## Never send

A server's environment values, headers or arguments. They hold keys and tokens, and nothing in them is needed: the request refuses fields it does not know.

## Showing the answer

- Each model with its `notes` in order, each with its date: retired, retires on a day, redirected (requests keep succeeding, answered and billed as the other model; on a router's route, the maker's redirect), the replacement the provider names (`replacement`, in the provider's own words, with the page it was read on) or that none is recorded (`no_replacement`), closed to new accounts, open only to organizations its maker approved (`approval_required`, with the program and its page), answering only on the caller's own provider key through a router (`own_key_required`), leaving, undescribed (still on the provider's list, but no source describes that id, or it is a second id of a model listed under another), deprecated, an end a catalog claims, a new price ahead, a preview. A model with no notes has nothing ahead recorded on `checked_on`; say exactly that.
- A `replacement` is the provider's word about its own offering. Quote what it `says`, qualifiers included, and point to its `url` for how to move; say nothing it does not say.
- Each server with how it was found (`matched_by`), the systems it is for, and its `notes`: not listed, not first-party with the owner's own option, deprecated, a vulnerability with its id, a remote not answering since a day, a pattern flag (a reason to read its tools, not a finding).
- Each server's `log`: what changed about it in the last 30 days, newest first.
- Never call a server safe or a model fine. A server with no notes has nothing recorded against it on that day.
- Offer the `/architect` page or a `stack` call to replace what is ending, and say the user can watch a stack there to be emailed when it changes.
