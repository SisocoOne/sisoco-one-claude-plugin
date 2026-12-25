# Sisoco One for Claude

See which companies and funds may need debt next, in the UK, US and Europe. Check and monitor UK and EU companies from the official registers. All straight from Claude. Built for private markets and family office teams, lenders, credit, procurement and compliance: anyone who needs to know who owns a company, whether it is still trading, and what changed.

Company checks return facts from official registers, each with a link to the record. Sources: Companies House, The Gazette, the French company register, BODACC (France), GLEIF, and the UK, EU and US (OFAC) sanctions lists. Checks are facts, never scores, verdicts or financial advice. Debt opportunities come from official UK, US and EU sources; an indicative size says so, and UK ones carry a likelihood grade. Sanctions results are possible matches for a person to review.

## Install

In Claude, find **Sisoco One** in the directory and press **Connect**. In Claude Code:

```
/plugin install sisoco-one --marketplace SisocoOne/sisoco-one-claude-plugin
```

## What you get

**The Sisoco One connector** (`https://api.sisoco.co.uk/mcp/account`): sign in with your email and press Allow. A free account is created if you have none. With Sisoco One Origination, two more tools bring debt opportunities in the UK, US and Europe. Tools: company check, search, officers, ownership chain (persons with significant control, followed upwards), LEI record and parents, recent events, and monitoring (watch a list of companies, then ask what changed).

**Skills** that turn the tools into ready workflows:

| Skill | What it does |
|---|---|
| `debt-opportunities` | Who may need debt next, and why, with the source and filed figures where available. Needs Sisoco One Origination. |
| `counterparty-check` | One company: identity, status, owners, officers, charges, insolvency, overdue filings and possible sanctions matches, as a sourced brief. |
| `private-markets-diligence` | A target, co-investor, GP or portfolio company: ownership and control chain, group and LEI links, red flags from the registers, and what to verify next. |
| `portfolio-monitoring` | Watch a list of holdings, borrowers, suppliers or counterparties (up to 100 per call) and confirm what is watched. |
| `watchlist-digest` | What changed across everything you watch since a date or your last digest, grouped by severity. |
| `kyb-onboarding` | A know-your-business pack for onboarding a client, supplier or investee: the facts and sources a compliance file needs. |

## Plans and pricing

Plans are sized by the companies you watch; each company check costs one lookup from your plan. Debt opportunities use no lookups. See [plans](https://api.sisoco.co.uk/plans).

## Data and privacy

The plugin sends only what you ask Claude to check (company names, numbers, LEIs) to Sisoco One at `api.sisoco.co.uk`, over the connector you approved. Nothing else is read, run or sent. Connected apps are listed on your [account page](https://api.sisoco.co.uk/app#connections), where you can disconnect them. Privacy notice: https://api.sisoco.co.uk/privacy. Terms: https://api.sisoco.co.uk/terms.

## Support

info@sisoco.co.uk · 020 3951 3810 · Sisoco Partners Ltd, 118 Pall Mall, London SW1Y 5ED. Documentation: https://api.sisoco.co.uk/docs/mcp and https://api.sisoco.co.uk/docs/debt-opportunities.
