# Oh Fax for Hermes

Fax a PDF to any US or Canadian fax number from Hermes. It costs $2 per fax, up to 100 pages. You pay by card on a Stripe page, and nothing is sent before that.

No account, no API key and no fax machine.

## Install

```bash
hermes plugins install ohfax
hermes plugins enable ohfax
```

Start a new session and ask, for example:

> Fax this PDF to 512-555-0123 and show me the price first: https://example.com/form.pdf

> I need to fax a form on my computer to my doctor's office at 512-555-0123.

> Was my fax delivered?

If the PDF is on your computer, Hermes gives you a link to ohfax.com with the fax number filled in. You add the PDF there and pay.

## What it costs

- **Sending:** $2 per fax, up to 100 pages. Your card is held when you pay and charged only when the fax is delivered.
- **Receiving:** a US fax number for 7 days, 30 days or by the month. Hermes can show you the current prices. The monthly plan renews until you cancel it.

## What's in it

This is an Agent Plugins v1 package with configuration only: `plugin.json`, `mcp.json` and one skill, `ohfax:send-a-fax`. It has no code of its own.

The tools come from Oh Fax's MCP server at `https://app.ohfax.com/mcp/connect`:

| Tool | What it does |
| --- | --- |
| `quote_fax` | Checks the number and PDF, and returns the price and a payment link. Sends nothing. |
| `send_fax` | Prepares the payment page for a quote. The fax goes out after you pay there. |
| `get_fax_status` | Shows whether a fax was delivered |
| `get_fax_receipt` | Returns the receipt for a finished fax |
| `list_receive_plans` | Shows prices for a US fax number |
| `buy_receive_number` | Prepares the payment page for a US fax number |
| `get_receive_status` | Shows whether your number is ready |

No tool can charge your card. You always pay on the Stripe page yourself.

## Approvals

The package marks the server `untrusted`, so Hermes asks you before every Oh Fax tool call until you allow that tool. In unattended runs Hermes refuses the calls unless the tool is on your allowlist.

## Where your data goes

- Tool calls go over HTTPS to `app.ohfax.com` and nowhere else. The package stores nothing on your computer.
- Oh Fax gets the fax number, the PDF and any email address you give. It doesn't get your chat.
- `?ref=hermes` in the server address and `utm_source=hermes` on our links tell us a request or visit came from this plugin. They don't identify you.
- We use Telnyx to deliver faxes, Stripe for payments, Cloudflare for hosting and storage, and Resend to email you incoming faxes. We don't store full card numbers.
- Your document is deleted about 24 hours after the fax is delivered or fails. We keep the fax number, page count, times and delivery status.
- The ohfax.com and payment pages you open in a browser use analytics and ad measurement, which the privacy policy covers.
- The tools run on Oh Fax's server, so the commit pinned in the catalog doesn't cover them.

[Privacy](https://ohfax.com/privacy) · [Terms](https://ohfax.com/terms) · support@ohfax.com

MIT License.
