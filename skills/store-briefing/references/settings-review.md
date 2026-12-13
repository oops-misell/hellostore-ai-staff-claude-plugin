# Reviewing AI Staff settings

## Read (once each)

`get_store_settings`, `list_knowledge_gaps`, `get_morning_report_summary`, `list_open_inquiries`. Read at most one or two inquiries with `get_inquiry` as evidence. Never copy customer text into a setting.

## Talk about screens, not field names

`get_store_settings` returns `labels` with the name of each setting as shown in the admin, in Japanese and English, with a note on what it does. Use those names. Do not show internal keys such as `recommend` or `replyDue`.

## What to look at

| Sign | What to suggest |
|---|---|
| Tone or greeting is still the default | A sentence that fits how this store sells |
| Rules are default or thin | Missing topics that inquiries ask about (returns, exchanges, hours, contact) |
| A topic in knowledge gaps or inquiries is not covered | Text to add to knowledge |
| Rules and knowledge disagree | Ask the owner which is right |
| Handoff is off while AI Staff offers it for unanswered questions | Turn handoff on |
| Order tracking is off | Suggest it only for stores that ship physical goods |
| Chat recording or morning report is off | Say what the owner will not see without it |

An empty knowledge-gap list does not mean there were no unanswered questions: groups under the privacy threshold are not shown. The customer ID for Shopify Flow being off is normal; do not report it.

## Answer

At most three items, most important first. For each: what is missing, the evidence, where to change it (admin screen name), and the exact text to add. Where a store fact is unknown (deadline, fee, hours), leave a clear placeholder and ask; do not guess. Do not put email addresses, phone numbers, order numbers or customer names in settings text.

## Applying a change

Only when `propose_settings_change` is offered. Otherwise give the text for the owner to paste in the admin.

1. When the owner picks an item, call `propose_settings_change`. Use append mode when adding to existing text.
2. Show the before and after, and ask whether to apply it.
3. Call `apply_settings_change` only after an explicit yes.
4. Say that shoppers see the change now and that it can be undone.

Do not apply text that still has placeholders. To undo, use `list_settings_changes`, then `propose_settings_revert`, show the preview, and apply after a yes.
