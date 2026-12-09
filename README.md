# Overhearly for Claude

Overhearly finds people on X who need your product right now: people describing the problem you solve, asking for a tool like yours, or complaining about a competitor. For each person you get their post, why they fit, and the message to send in your own voice: a comment under their post, a reply in the thread, or a DM.

Overhearly never posts, replies, DMs, likes or follows from your account. You send every message yourself.

## What's inside

- **Connector:** the Overhearly MCP server at `https://overhearly.com/mcp` (remote, OAuth sign-in with X).
- **Skill:** `find-customers-on-x`, which tells Claude how to run a search, show the leads, and hand you each message.

## Install and connect

1. Install the plugin from the Claude directory, or in Claude Code run:

   ```
   /plugin install overhearly --marketplace shken1/overhearly-claude-plugin
   ```

2. When Claude asks you to connect Overhearly, sign in with X. New here? That creates your account; no card is needed to connect.
3. Approve the connection on the Overhearly screen. You can disconnect any time in Overhearly's Settings.

Then ask: "Find customers for my product https://example.com".

## Tools

| Tool | What it does |
|---|---|
| `find_customers` | Starts a search for people who need your product. The first time it's a free sample; with a plan, a daily search. |
| `list_leads` | The people found, with their post, why they fit, status and next step. |
| `get_draft` | The message to send one lead: a comment, a thread reply or a DM. |
| `mark_sent` | Records that you sent the message. |
| `close_lead` | Closes a lead (tried, paid, not interested, not a fit). |
| `get_product_profile` | Your product profile, plan and search status. |

## Plans

Connecting is free, and every X account gets one free sample search with a ready first message for the best lead. Daily searches and drafts for every lead come with the 3-day free trial ($29/month after).

## Links

- Docs: https://overhearly.com/assistants
- Privacy policy: https://overhearly.com/privacy
- Terms: https://overhearly.com/terms
- Support: support@overhearly.com
