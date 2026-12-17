# MemorySync

Long-term user memory for Dify apps — recall relevant context before LLM
calls, remember new facts, search memories, and manage them across
conversations, apps, and every other MemorySync surface.

[MemorySync](https://memorysync.io) is a hosted memory service: facts a user
shares in one conversation are recallable in every later conversation — and
from any other MemorySync-connected surface (LangChain, Flowise, n8n, Zapier,
Claude Code, and more).

- **Source repository:** https://github.com/memorysyncio/memorysync-dify
- **Documentation:** https://docs.memorysync.io/guides/dify
- **Privacy policy:** [PRIVACY.md](PRIVACY.md)

## Requirements

- A MemorySync account and API key — sign up at
  [app.memorysync.io](https://app.memorysync.io) (free plan available).
- Outbound HTTPS access from your Dify instance to `api.memorysync.io`
  (or your configured base URL). No inbound connections, webhooks, or other
  services are required.

## Setup

1. Install the plugin from the Dify Marketplace (or import the `.difypkg`).
2. In [app.memorysync.io](https://app.memorysync.io) go to
   **Settings → API Keys** and create a key inside a project.
3. In Dify, open **Integrations → Tool Plugin → MemorySync** (**Plugins** in
   older Dify versions) and add your key (`ms_...`) under **Authorization**.
   Leave **Base URL** empty for the MemorySync cloud — it exists only for
   staging environments. Credentials are validated against the live API on
   save.

## Tools

| Tool | What it does |
| --- | --- |
| **Recall Context** | Returns a prompt-ready block of the user's relevant memories for a query — wire it into any LLM node's context. |
| **Remember** | Sends the user's message (or a fact about the user) to fact extraction; only the durable facts in it are stored as memories, each with its own id. Node re-runs and retries of the same message are recognised and not processed twice. Assistant messages are not stored as memories. |
| **Search Memories** | Scored JSON list of matching memories (capped at 25), each with a usable numeric id. |
| **Forget Memory** | Deletes exactly ONE memory by numeric id, loudly. There is deliberately no delete-everything tool. |

## Usage

A typical chatflow wires two tools:

1. **Recall Context** runs before your LLM node — pass the user's message as
   `query` and inject the returned `context` into the LLM's system prompt.
2. **Remember** runs after the reply — pass the user's message as `content`.
   MemorySync extracts the durable facts in it so future conversations
   recall them. Assistant replies are not stored as memories, so there is no
   need to remember them.

Remember reports what happened in its JSON output: `status` is `accepted`
(sent to fact extraction, `stored_as: "facts"`), `skipped` (nothing saved —
`processing_status` says why: an assistant message, a message with nothing
worth remembering, or the monthly quota; `already_exists: true` when the same
message was already sent) or `error`.

User identity resolves automatically from Dify's runtime user, so each of
your end users gets their own private memory space. The optional `user_id`
parameter is used only when Dify passes no end user (in agent apps the model
fills it, so it never replaces Dify's user); with neither, the tools return
an error and send nothing. Sessions are recorded as
`dify::<conversation_id>`.

Behavior under failure: every call runs under a 10-second budget and returns
structured, branchable JSON (`status: ok / error`) instead of raising —
a slow or unreachable memory service never hangs a workflow node. Monthly
plan limits degrade silently server-side (writes accepted without storing,
recalls return empty) so production flows keep answering.

## Upgrading from 1.1.0

1.2.0 has one breaking change: memories always belong to Dify's end user (the
API `user` field, or the web-app user). In 1.1.0 a `user_id` value took
priority over Dify's user, so a workflow that wired `user_id` to its own
variable now stores and reads memories under Dify's end user whenever Dify
passes one. To keep using its own ids, send them as Dify's user. Memories
stored under the old ids stay in your MemorySync account.

Two smaller changes: with no Dify user and no `user_id`, the tools return an
error instead of using one shared `default` user, and Forget Memory reports
`not_found` for an id that does not belong to the end user (nothing is
deleted).

## Support

- Docs: https://docs.memorysync.io/guides/dify
- Email: support@memorysync.io
