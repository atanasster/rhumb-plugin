# Rhumb for Claude Code

Rhumb answers two questions an agent asks while it builds: which AI model to call on the providers you already have (with the provider's own model id, today's price and the reason), and what an agent should connect for each system it works with (that system's own MCP server or command-line tool). It answers from catalogs refreshed every day at [rhumbdata.com](https://rhumbdata.com).

This plugin holds:

- the `rhumb` skill, which tells Claude when to ask Rhumb and what to send;
- the Rhumb MCP server (`https://rhumbdata.com/v1/mcp`).

## Install

```
/plugin marketplace add atanasster/rhumb-plugin
/plugin install rhumb@rhumb
```

No key is needed to try it: without one the server answers 20 tool calls a day from your address, every tool but `plan`. For more, and `plan`, get a free key at https://rhumbdata.com/sign-up and add the server with it:

```
claude mcp add --transport http rhumb https://rhumbdata.com/v1/mcp --header "Authorization: Bearer $RHUMB_KEY"
```

## What it sends

Provider and system names, and the needs you state. Never your provider keys, your prompts' contents or your files. Calls to your model providers go straight from your code to them; Rhumb is never in that path.

## About the listings

Rhumb lists MCP servers, skills and products from public records by fixed rules. A listing is not an endorsement, nothing listed was reviewed by Rhumb, and nothing is called safe. Read a server or skill before you install it.

This repository is generated from Rhumb's own; changes to the skill are made there. Docs: https://rhumbdata.com/docs/agents
