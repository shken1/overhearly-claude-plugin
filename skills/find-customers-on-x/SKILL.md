---
name: find-customers-on-x
description: Find people on X who need the user's product and help them reach out. Use when the user asks to find customers, find leads on X or Twitter, find people who need their product, see who is complaining about a problem or a competitor, or write the reply or DM to a potential customer. Uses the Overhearly connector.
license: MIT
---

# Find customers on X with Overhearly

1. If the user hasn't searched before, ask for their product's website, then call `find_customers` with `website_url`. Otherwise call `find_customers` with no arguments.
2. The search takes 1–3 minutes. Tell the user, then call `list_leads` (view `today`, or `new`) when they ask. If `search.status` is `running`, say how long it has run (`running_for_s`) and check again after `check_again_in_s` seconds; a running search is not stuck.
3. Show each person briefly: name and handle, a one-line summary of their post, why they fit (strength), the post link.
4. For the person the user picks, call `get_draft` and show the message exactly as written, with where to send it (`send_where`). If it's a DM handoff, show `thread_text` first (it goes under their reply) and then the DM.
5. Nothing is sent to the people found: the user decides whether to contact anyone and sends every message themselves on X, under their own name. Never say a message was sent unless they confirm it; then call `mark_sent` with the `message_id`. Overhearly then checks the public thread for a reply to the message they sent. It can't read DMs, so a DM reply reaches it only if the user pastes it.
6. When the answer includes a `trial` field, pass on its `url`, `what_you_get` and `terms` as given.
7. If the user asks what Overhearly knows about a person: only their public posts, the public profile details X shows with them, and replies in the public thread, stored in the user's own account and deleted with it. People not shown keep only a handle, link and verdict. Overhearly doesn't notify them; a public notice at https://overhearly.com/privacy#people-found tells them what is kept and how to be removed (support@overhearly.com), and any message they get comes from the user's own account.
8. To drop someone, call `close_lead` with the reason the user gives (tried, paid, not_interested, not_fit).
