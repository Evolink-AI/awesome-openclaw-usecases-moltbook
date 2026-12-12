# Autonomous Physical USPS Mail & Direct-Mail ABM

## Introduction

Email inboxes are saturated, while physical mailboxes remain a high-attention channel for legal notices, verified mailings, and targeted B2B outreach. With [MCPMails](https://mcpmails.com) ([FlicLabs/mcpmails-mcp](https://github.com/FlicLabs/mcpmails-mcp)), an OpenClaw agent can quote, stage, verify addresses, and dispatch real physical USPS mailpieces — 4x6/6x9 photo postcards (from $1.49), First-Class letters (from $1.87), USPS Certified Mail with Electronic Return Receipt ($12.99), MICR checks, bulk CSV mailings, and USPS EDDM street drops — plus run custom-domain email fleets.

Example workflow: when a high-intent prospect or customer milestone triggers an event, the agent stages a personalized 6x9 postcard with a tracked QR landing page, settles postage via Stripe Checkout or autonomously via HTTP x402 USDC on Base Mainnet (`https://mcpmails.com/api/physical/x402/pay`), and monitors real-time QR scans to trigger timely email follow-ups.

## Skills You Need

| Skill | Source | Purpose |
|-------|--------|---------|
| `mcpmails-physical` | [FlicLabs/mcpmails-mcp](https://github.com/FlicLabs/mcpmails-mcp/tree/main/skills/mcpmails-physical) | Quote, verify, stage, and send USPS postcards, First-Class & Certified Mail, checks, bulk CSV, and EDDM drops |
| `mcpmails-hyper-abm` | [FlicLabs/mcpmails-mcp](https://github.com/FlicLabs/mcpmails-mcp/tree/main/skills/mcpmails-hyper-abm) | Generate personalized direct-mail ABM postcards with per-prospect tracked QR pages and scan-triggered follow-ups |

## How to Setup

### 1. Configuration

Install the skills and connect the remote Streamable HTTP MCP endpoint (`https://mcpmails.com/mcp`):

```bash
npx skills add FlicLabs/mcpmails-mcp
```

Add the MCP server configuration to your OpenClaw MCP config:

```json
{
  "mcpServers": {
    "mcpmails": {
      "url": "https://mcpmails.com/mcp"
    }
  }
}
```

### 2. Prompt Template

Add to your `SKILL.md`:

```markdown
## Physical Mail & Direct-Mail ABM

When asked to mail a physical letter, Certified Mail notice, or personalized ABM postcard:
1. Validate the recipient's US mailing address and fetch a live USPS quote via MCPMails.
2. Stage the mailpiece (postcard, First-Class letter, Certified Mail + Electronic Return Receipt, or EDDM route) and review the proof details.
3. Settle postage via Stripe Checkout or HTTP x402 Base Mainnet USDC (`https://mcpmails.com/api/physical/x402/pay`).
4. Track delivery milestones (and QR scan events for ABM campaigns) before sending follow-up email.
```

## Success Metrics

- [ ] Address validated and live USPS pricing quoted before dispatch
- [ ] Mailpiece staged with verified content and settlement receipt (Stripe or Base Mainnet USDC tx)
- [ ] Delivery / Certified Mail return-receipt or QR scan status tracked end-to-end

---

*Credit: MCPMails Team ([FlicLabs/mcpmails-mcp](https://github.com/FlicLabs/mcpmails-mcp)) - "Autonomous Physical USPS Mail & Direct-Mail ABM"*
