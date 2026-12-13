# Where numbers come from

| Number | Source | How it is counted | Day boundary |
|---|---|---|---|
| Sales, orders | Shopify | Placed orders; `total_sales` includes return adjustments | Store time zone |
| Sessions, visitors | Shopify | Shopify's own measurement | Store time zone |
| `visitsYesterday`, `topPagesYesterday` | AI Staff | Counted by the chat embed, only with the shopper's analytics consent | UTC |
| `conversationsYesterday` | AI Staff | Messages shoppers sent in chat | UTC |
| Open inquiries | AI Staff | Inquiries not closed right now | none |

- Shopify is the source for sales and orders.
- Shopify sessions and AI Staff visits differ in method and day boundary. Show them side by side only.
- In `topPagesYesterday`, show `label` as a readable name; `top` is the home page.
