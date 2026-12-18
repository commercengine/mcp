# Commerce Engine

Connect Claude to your Commerce Engine store. Work on products, categories,
inventory, media, coupons, promotions, sales channels and marketplaces, and
search and read orders, using your own account and permissions.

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
- “List the sellers waiting for approval on my marketplace.”

## What it does not do

The connector can read orders, but cannot cancel, refund or edit them. It can
find customers, but cannot edit them. Payment, store-setting, user and role
changes belong in the admin app. Marketplace channels are set up in the admin
app too, because they need the marketplace's API credentials, which never pass
through a chat.

## Privacy, help and disconnecting

The connector acts with your permissions. Claude receives tool results, which
can include customer details in orders. Review the
[privacy policy](https://www.commercengine.io/privacy-policy) and
[terms](https://www.commercengine.io/terms-of-use).

Uninstall the plugin from Claude's plugin manager to disconnect.

- [Connector documentation](https://www.commercengine.io/docs/ai/mcp-connector)
- [Contact support](https://www.commercengine.io/contact-us)

Licensed under [MIT](LICENSE).
