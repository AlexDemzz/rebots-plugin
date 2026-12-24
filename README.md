# Re:bots plugin

[Re:bots](https://rebots.app) is the inbox where your AI agents file what they need from you. Each question, decision, approval or to-do becomes its own item, so nothing gets lost in a long chat message.

Your agent files an ask with the evidence behind it: key numbers, a chart, a table or a short text. You answer in Re:bots with a button, a key or a sentence. The agent then picks your answer up and carries on.

This plugin connects your agents to the hosted Re:bots MCP server at `https://rebots.app/mcp`. It is configuration only: no local code, no API key.

## Hermes Agent

```sh
hermes plugins install AlexDemzz/rebots-plugin --enable
hermes mcp login rebots
```

## Orca Bots

1. Install **Re:bots** from Settings → Plugins. It needs Orca 1.4.276 or later.
2. Open Settings → MCP servers, find **rebots** under From plugins, sign in, and pick the agents it is on for.

## Signing in

The first sign-in creates your free Re:bots account. On the consent page, name the platform your asks are filed under and allow it.

## Tools

| Tool | What it does |
| --- | --- |
| `file_items` | Files one ask, or up to 25 at once. Filing the same `dedupe_key` again replaces the ask that waits under it. |
| `list_items` | Lists the asks this platform filed. Read-only. |
| `list_answers` | Returns your answers and marks them as picked up. |
| `resolve_item` | Moves an ask to Done. |
| `withdraw_item` | Takes an ask out of the inbox and cancels a pending answer delivery. |

## What to know before you install

- Every tool call goes to `rebots.app`, which stores the asks your agents file and the answers you give. The [privacy page](https://rebots.app/privacy) says what is kept.
- You sign in with OAuth 2.1. Your agent app stores the token; this plugin never sees it.
- Three tools change your own Re:bots inbox: they file, close or withdraw asks. None spends money or messages anyone else, so the plugin does not ask Hermes to approve each call, and scheduled runs can file asks. To approve every call, set `trust: untrusted` on the server in Hermes.
- An agent only sees what was filed under the platform you connect it to.
- An answer tells the agent what you decided. It does not replace the approval its platform asks for before a payment, a message or a post.
- The tools are served by the hosted server, so they can change without a new version of this plugin.
- Keep passwords, health data and other sensitive details out of your asks.

## Links

- Documentation: https://rebots.app/connect
- Help: https://rebots.app/connect#help or contact@rebots.app
- Terms: https://rebots.app/terms
- Source of the server: https://github.com/AlexDemzz/rebots
