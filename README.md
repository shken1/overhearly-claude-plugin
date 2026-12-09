# Overhearly for Claude

Overhearly finds people on X who publicly posted about the problem your product solves: people asking for a tool like yours, or complaining about a competitor. For each person you get their public post, why it fits, and a draft of the message you could send: a comment under their post, a reply in the thread, or a DM.

Nothing is sent to the people Overhearly finds. Overhearly never posts, replies, DMs, likes or follows from your account. You decide whether to contact anyone, and you send every message yourself, publicly or by DM, under your own name.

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

## What Overhearly reads and stores about the people it finds

**What it reads.** Only public information on X:

- Public posts that match your product, with the public profile details X shows next to each post: name, handle, bio, location, website, follower and post counts, account age and verification. The filter uses them to judge whether a post comes from a likely customer.
- After you send a public message, Overhearly checks the public thread for a reply to the message you sent. If you marked a message as sent by hand (so its link isn't known), it reads that person's latest public posts, at most once an hour, to find their reply in the same conversation.

**What it never reads.** DMs, private or protected accounts, or anything that isn't public. A reply someone sent you by DM reaches Overhearly only if you paste it in. Beyond what's listed here, it reads nothing about them.

**What it stores.** Only inside your own account, visible to no one else:

- for each person shown to you: their handle and display name, follower count, the public post (text, link and date), and a short note on why it fits your product
- for each search, the public posts it looked at, with each author's bio and why the post was or wasn't a fit
- your drafts, the messages you sent, the public replies found, the replies you pasted, and your notes

Each person shown to you keeps only their latest matching post. Nothing is shared between Overhearly accounts, sold, or used for advertising.

**How long.** It's deleted with your account. Anyone who appears in results can ask for their posts to be removed by emailing support@overhearly.com. Details: https://overhearly.com/privacy

## Tools

| Tool | What it does |
|---|---|
| `find_customers` | Starts a search for people who need your product. The first time it's a free sample; with a plan, a daily search. |
| `list_leads` | The people found, with their post, why they fit, status and next step. |
| `get_draft` | The message to send one lead: a comment, a thread reply or a DM. |
| `mark_sent` | Records that you sent the message, so Overhearly checks the public thread for a reply to the message you sent. |
| `close_lead` | Closes a lead (tried, paid, not interested, not a fit). |
| `get_product_profile` | Your product profile, plan and search status. |

## Plans

Connecting is free, and every X account gets one free sample search with a ready first message for the best lead. Daily searches and drafts for every lead come with the 3-day free trial ($29/month after).

## Links

- Docs: https://overhearly.com/assistants
- Privacy policy: https://overhearly.com/privacy
- Terms: https://overhearly.com/terms
- Support: support@overhearly.com
