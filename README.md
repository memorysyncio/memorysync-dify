<p align="center">
  <a href="https://memorysync.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/memorysyncio/.github/main/assets/logo-mark-white.png">
      <img src="https://raw.githubusercontent.com/memorysyncio/.github/main/assets/logo-mark-black.png" alt="MemorySync" height="44">
    </picture>
  </a>
</p>

<h1 align="center">MemorySync for Dify</h1>

<p align="center"><b>Long-term user memory for Dify apps.</b></p>

<p align="center">
  <a href="https://marketplace.dify.ai/plugin/memorysync/memorysync"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmarketplace.dify.ai%2Fapi%2Fv1%2Fplugins%2Fmemorysync%2Fmemorysync&query=%24.data.plugin.latest_version&prefix=v&label=dify%20marketplace&color=black" alt="Dify Marketplace version"></a>
  <a href="https://github.com/memorysyncio/memorysync-dify/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-black" alt="MIT license"></a>
  <a href="https://docs.memorysync.io/guides/dify"><img src="https://img.shields.io/badge/docs-memorysync-black" alt="Docs"></a>
</p>

<p align="center">
  <a href="https://docs.memorysync.io/guides/dify">Documentation</a> ·
  <a href="https://memorysync.io">Website</a> ·
  <a href="https://x.com/memorysyncio">X</a>
</p>

What a user tells your Dify app in one conversation is there in the next one. The plugin adds four tools to chatflows, workflows and agents: recall, remember, search and forget.

MemorySync's memory engine runs as a managed service. This repository is the open-source Dify plugin for it.

## Installation

1. Install it from the [Dify Marketplace](https://marketplace.dify.ai/plugin/memorysync/memorysync).
2. [Create a MemorySync account](https://app.memorysync.io/register) (there is a free plan), then create a key under **Settings → API Keys**, inside a project. Give it **Read** and **Write** permissions, plus **Delete** if you use Forget Memory.
3. In Dify, open **Integrations → Tool Plugin → MemorySync** (**Plugins** in older Dify versions) and add the key (`ms_...`) under **Authorization**. Leave **Base URL** empty. Dify checks the key against the live API when you save it.

You need Dify 1.14 or later, cloud or self-hosted, with outbound HTTPS to `api.memorysync.io`. The plugin needs no inbound connections or webhooks.

## Quickstart

In a chatflow, recall before the LLM node and remember after it:

1. Add **Recall Context** before the LLM node. Pass the user's message as `query`.
2. Reference its `text` output in the LLM node's prompt.
3. Add **Remember** after the LLM node. Pass the user's message as `content`.

## Try it

Publish the app and open it in your browser.

1. Say: "I'm vegetarian and I live in Austin."
2. Wait a few seconds. Facts are extracted in the background.
3. Start a new conversation in the same browser and ask: "Where should I eat tonight?"

**Recall Context** brings back what you said in the first conversation, so the model can suggest vegetarian places in Austin.

## Tools

| Tool | Inputs | What it does |
| --- | --- | --- |
| **Recall Context** | `query`, `top_k` (1 to 25, default 5) | Returns a prompt-ready block of the user's relevant memories. |
| **Remember** | `content`, `role` (default `user`) | Sends the message to fact extraction. Only the durable facts in it are stored, not the text. |
| **Search Memories** | `query`, `limit` (1 to 25, default 5) | Returns a scored JSON list of memories with their ids. |
| **Forget Memory** | `memory_id` | Deletes one memory by its numeric id. There is no delete-everything tool. |

### Whose memory it is

Memories belong to Dify's end user: the API `user` field, or the web-app user. There is nothing to wire. Every tool also takes an optional `user_id`, used only when Dify passes no end user. With neither, the tools return an error and send nothing.

### What the tools report

Every tool returns JSON with a `status` you can branch on.

| Tool | `status` |
| --- | --- |
| **Recall Context**, **Search Memories** | `ok` or `error` |
| **Remember** | `accepted` (sent to fact extraction), `skipped` (nothing saved, `processing_status` says why) or `error` |
| **Forget Memory** | `deleted`, `not_found` or `error` |

- **Re-runs are safe.** Remember recognizes a message it already sent in the same conversation and does not process it twice.
- **Only user messages become memories.** Assistant messages are acknowledged and not stored.
- **A failure does not stop the workflow.** Requests time out after 10 seconds and come back as `error`.
- **Plan limits do not break the app.** At the monthly limit nothing new is stored and recall comes back empty.

## Upgrading from 1.1.0

1.2.0 has one breaking change: memories always belong to Dify's end user (the API `user` field, or the web-app user). In 1.1.0 a `user_id` value took priority over Dify's user, so a workflow that wired `user_id` to its own variable now stores and reads memories under Dify's end user whenever Dify passes one. To keep using its own ids, send them as Dify's user. Memories stored under the old ids stay in your MemorySync account.

Two smaller changes: with no Dify user and no `user_id`, the tools return an error instead of using one shared `default` user, and Forget Memory reports `not_found` for an id that does not belong to the end user (nothing is deleted).

## Privacy

The plugin sends the text you pass to its tools, the end-user id and the conversation id to the MemorySync API, using your API key. See [PRIVACY.md](https://github.com/memorysyncio/memorysync-dify/blob/main/PRIVACY.md) and the [MemorySync privacy policy](https://memorysync.io/legal/privacy).

## Documentation and support

- [Dify guide](https://docs.memorysync.io/guides/dify): wiring, quotas, local packages and troubleshooting
- [Source code](https://github.com/memorysyncio/memorysync-dify) and [issues](https://github.com/memorysyncio/memorysync-dify/issues)
- [Other integrations](https://memorysync.io/integrations) that share the same memory
- Email: [rafay@memorysync.io](mailto:rafay@memorysync.io)

## Contributing

Issues and pull requests are welcome. Start with the [contributing guide](https://github.com/memorysyncio/.github/blob/main/CONTRIBUTING.md).

## License

[MIT](https://github.com/memorysyncio/memorysync-dify/blob/main/LICENSE)
