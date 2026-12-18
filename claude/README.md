# Commerce Engine

Connect Claude to your Commerce Engine store. Work on your catalog, offers,
sales channels, marketplace, shipments, customers and store settings, read your
orders, and chart your store's numbers, using your own account and permissions.

The plugin adds one remote MCP server, the hosted Commerce Engine connector. It
runs nothing on your machine and holds no credentials.

```text
https://mcp.commercengine.io/mcp
```

## Install

In Claude Code:

```text
/plugin install commerce-engine --marketplace commercengine/mcp
```

## What it can do

- **Catalog:** products, variants, categories, attributes, inventory and media.
- **Selling:** coupons, promotions, loyalty programs, storefront sales channels,
  and marketplace listings, prices, reviews and sellers.
- **Orders and shipments:** search and read orders, receipts and invoices; create,
  update, merge, approve, reject and cancel shipments.
- **Customers:** create and update customers, their groups, attributes and
  required documents.
- **Analytics:** answer questions about sales, orders, customers and traffic, and
  draw the answer as a chart.
- **Store setup:** tax, brand, credit line, payout and shipping settings,
  warehouses, shipping zones and methods, webhooks, templates and policies, and
  imports from Shopify and WooCommerce.

## What you need

A Commerce Engine admin account with access to a store. Sign in with your usual
Commerce Engine login and approve the consent page. No API key, client secret or
custom header is needed.

In Claude Code, run `/mcp` after installing, select the Commerce Engine server
and choose **Authenticate**.

## Sandbox and Live

New connections start in **Sandbox**. Ask which environment and stores Claude
can reach before working. Sandbox and Live stores are separate; their IDs do not
carry across environments.

To change environment, ask Claude to switch. It returns a link to Commerce
Engine's admin app, where **you** approve the switch. Claude cannot switch to
Live by itself.

**Sales channels and marketplace sellers are organisation-wide. Changes to them
affect Live even while the connection is in Sandbox.**

Review tool approvals before making changes, and avoid blanket approval for
updates, deletes, publishing and syncing in Live.

## Try it

- “Which environment are you in, and which stores can you reach?”
- “Find the Linen Shirt and show me its description.”
- “Create a category called Accessories under Men.”
- “Find the WELCOME10 coupon.”
- “Show me the most recent orders.”
- “Chart net revenue by day for the last 30 days.”
- “List the sellers waiting for approval on my marketplace.”

## What it does not do

It moves no money: it takes no payments and makes no refunds. Cancelling a
shipment refunds nothing; to refund a customer, cancel and refund the shipment in
the admin app. It reads orders and cannot edit or cancel them. It reads team
members and cannot change users or roles, and it reads payment integrations
without changing them. Marketplace channels are set up in the admin app, because
they need the marketplace's API credentials, which never pass through a chat.

## Privacy, help and disconnecting

The connector acts with your permissions. Claude receives tool results, which
can include customer details in orders. Review the
[privacy policy](https://www.commercengine.io/privacy-policy) and
[terms](https://www.commercengine.io/terms-of-use).

Uninstall the plugin from Claude's plugin manager to disconnect.

- [Connector documentation](https://www.commercengine.io/docs/ai/mcp-connector)
- [Contact support](https://www.commercengine.io/contact-us)

Licensed under [MIT](LICENSE).
