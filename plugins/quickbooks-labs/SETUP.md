# Intuit QuickBooks Setup Guide

Intuit QuickBooks is a skills plugin. It bundles no local server and no credentials: every tool comes
from a hosted MCP connector declared in the plugin's `.mcp.json`.

## Install the plugin

**Upgrading from ClaudeBooks?** Intuit QuickBooks is the new name for ClaudeBooks, but it installs as
a separate plugin: it does not replace ClaudeBooks, and with both enabled Claude sees two copies
of every skill and tool. Before you install, open **Cowork → Customize → Plugins** and remove
**ClaudeBooks**.

1. Download the latest release,
   [`quickbooks-labs.plugin`](https://static.boon.intuit.com/quickbooks-labs/quickbooks-labs.plugin), or
   build it (`pnpm build:mcp-plugin` writes `claudebooks/dist/quickbooks-labs-<version>.plugin`).
2. In Claude Desktop, open **Cowork → Customize → Plugins**, upload the file, and enable
   **Intuit QuickBooks**.
3. Start a **new** chat or Cowork task. The skills load in a normal chat as well as in Cowork. A
   conversation that is already open keeps the skill list it started with. If a new chat still
   does not list the skills or the Intuit QuickBooks connector, quit Claude Desktop completely and
   open it again.
**For a business owner**

4. Type `/` and confirm these commands are listed:

   - `/intuit-quickbooks:onboard`
   - `/intuit-quickbooks:configure`
      - `/intuit-quickbooks:categorize-transactions`
   - `/intuit-quickbooks:review-bank-feed`
   - `/intuit-quickbooks:switch-company`
   - `/intuit-quickbooks:connect-bank`
   - `/intuit-quickbooks:reconcile`
   - `/intuit-quickbooks:create-reports`
   - `/intuit-quickbooks:qb-labs-feedback`

If they are missing, or `/claudebooks:` skills are still listed, remove the installed Intuit QuickBooks
plugin and any ClaudeBooks plugin, upload the latest file, restart Claude Desktop, and open another
new chat.
Claude Desktop caches plugins by version, so uploading a file with the same version over an
installed one keeps the old skills.

The guided workflows come only with the plugin. Connecting the Intuit QuickBooks connector on its own
gives Claude the QuickBooks tools but none of these skills.

**Each seat connects on its own.** A connector belongs to the Claude account that added it. On a
Team or Enterprise plan, everyone who uses Intuit QuickBooks installs the plugin and adds the
connector on their own seat.

**Connect QuickBooks once.** The plugin page lists its own Intuit QuickBooks connector, and that row
reads **Not added** until you add it there, even when Intuit QuickBooks is already connected under
**Settings → Connectors**. That row is a second connection to the same QuickBooks service. With
two connected, Claude sees every QuickBooks tool twice and may mix the two when it picks a company.
If Intuit QuickBooks, or the older ClaudeBooks connector, is already connected, leave the plugin row
**Not added**; the plugin still supplies the skills. Add the plugin's connector only when no
Intuit QuickBooks connector is connected yet.

The skills are tested on Sonnet. On Haiku, Claude may skip the steps that load another skill or a
skill's reference files, so choose Sonnet for onboarding.

## Connect your services

Follow the Intuit QuickBooks connector's guidance to get started.

**For a business owner**

Run `/intuit-quickbooks:onboard`. After QuickBooks is connected, it shows a connection status card.
The card lists the bank and card accounts that already feed QuickBooks. With none connected,
that list is omitted and the card explains why to connect a bank. The connect button is Connect Securely. The link itself happens in
QuickBooks in your browser.
Onboarding then offers one next step: categorize, reconcile, or a health report.

| Connector | `.mcp.json` server | Required | Used for |
| --- | --- | --- | --- |
| QuickBooks | `intuit-quickbooks` | Yes | Company, accounts, transactions, bank feeds, imports, and reports |

## Considerations

**Where bank transactions wait in QuickBooks**

Bank and card transactions that are waiting to be categorized are on the **For review** tab of
**Transactions → Bank transactions** in QuickBooks Online; older QuickBooks menus call that page
**Banking**. A transaction leaves **For review** once it posts. The ones Claude leaves for you stay
there.

**Declared connectors**

The plugin declares only the Intuit QuickBooks connector. Connect any other service separately in
Claude if you want it available; Intuit QuickBooks skills do not depend on it.

**Live report Artifacts**

`/intuit-quickbooks:create-reports` can build a live Artifact that reruns its report each time someone
opens it. The published page can call only connectors on the viewer's claude.ai account, not the
plugin's `.mcp.json` servers, so live reports need:

- the hosted Intuit QuickBooks connector added under **Settings → Connectors** on claude.ai, for the
  creator and for each viewer; and
- on Team and Enterprise, an org Owner turning on **Enable artifact connectors** under
  **Settings → Capabilities**; and
- **AI-powered artifacts** turned on under **Settings → Capabilities → Visuals**.

Without all three, the skill builds a snapshot and says what would make it live. Live Artifacts can be
shared inside a Team or Enterprise organization; viewers outside the organization see no data.

**Reports without Artifacts**

To keep a report off hosted pages, ask for it as a table in chat or as a local file. The skill then
publishes nothing. When Artifacts are turned off, reports appear in chat.

**Company choice**

The QuickBooks company you pick is saved for your account, so every conversation uses it until you
pick another.
