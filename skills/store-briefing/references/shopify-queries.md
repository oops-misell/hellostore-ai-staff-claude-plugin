# Reading totals through a Shopify connector

Send these as read-only Admin GraphQL queries with the connector's query tool.

## 1. ShopifyQL (try first)

```graphql
query {
  shopifyqlQuery(query: "<ShopifyQL>") {
    tableData { columns { name dataType displayName } rows }
    parseErrors
  }
}
```

If `parseErrors` is not empty, fix the query and send it once more. If access is denied, use section 2.

Sales and orders, yesterday against the same weekday:

```
FROM sales SHOW total_sales, orders SINCE startOfDay(-1d) UNTIL endOfDay(-1d) COMPARE TO previous_week
```

Sessions and visitors:

```
FROM sessions SHOW sessions, online_store_visitors SINCE startOfDay(-1d) UNTIL endOfDay(-1d) COMPARE TO previous_week
```

`DURING yesterday` means the last 24 hours, not the calendar day, so do not use it. For other periods change `SINCE` and `UNTIL`.

## 2. Counting orders (when ShopifyQL is not available)

Use the store's time zone for the day boundaries.

```graphql
query {
  orders(first: 250, sortKey: CREATED_AT,
    query: "created_at:>='<start>' created_at:<'<end>' -status:cancelled -test:true") {
    nodes { currentTotalPriceSet { shopMoney { amount currencyCode } } }
    pageInfo { hasNextPage endCursor }
  }
}
```

Read further pages while `hasNextPage` is true. Call the result "order total", not sales. Sessions are not available this way. Do not request customer names, addresses or email addresses.
