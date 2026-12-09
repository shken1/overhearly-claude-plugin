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

**Reads:** only public information on X. That's public posts that match your product, with the public profile details X shows next to them (name, handle, bio, location, website, follower and post counts, account age, verification), which the filter uses to judge fit. After you send a public message, it checks the public thread for a reply to the message you sent. For a message you marked as sent by hand, it reads that person's latest public posts to find their reply: only while you have Overhearly open, at most once an hour, and for 7 days at most after your last message. It stops once they reply or you close the lead. It never reads DMs or private or protected accounts. A DM reply reaches Overhearly only if you paste it in.

**Stores**, only inside your own account:

- for people shown to you: handle, display name, bio, follower count, their matching public posts, and why they fit your product
- your drafts, the messages you sent, the replies found or pasted, and your notes

For people not shown to you, a finished search keeps only their handle, the post's link and the verdict, so the same post isn't judged twice. Nothing is shared between accounts, sold, or used for advertising.

**Are the people found told?** Overhearly doesn't message or notify them; it never contacts anyone. What they're told comes from two places:

- A public notice for them at https://overhearly.com/privacy#people-found says what is read and kept about them, why, for how long, and how to be removed.
- If you contact someone, your message comes from your own X account under your own name, so they see who wrote to them.

**Removal:** everything is deleted with your account. Anyone who appears in results can email support@overhearly.com to be removed from every account and skipped by future searches. Details: https://overhearly.com/privacy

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
