# Tofu Field Service for Claude Code

This plugin is for Tofu Field Service accounts. It lets Claude read all the businesses you own in Tofu: invoices, estimates, clients, jobs, schedule, team and each business's own price list. It cannot create or change records, send invoices or reminders, or take payments. Use the Tofu app for those actions.

## Connect

After you add the plugin, connect the Tofu connector: sign in with your Tofu account and press Allow. One connection covers all the businesses you own in Tofu. Adding the plugin alone gives Claude no access to your data.

Ask in your own language, for example:

- Who owes me money? What is overdue?
- What is on my schedule today?
- What needs my attention today?

## Skills

| Skill | What it reads |
|---|---|
| Who owes me | Outstanding and overdue invoices, grouped by client and currency |
| What is on today | Visits and jobs on the schedule, including unassigned visits |
| Client overview | One client's contacts, balances, open invoices, estimates, jobs and notes |
| Suggest price | Matching entries in the business's own price list, with unset prices identified |
| Morning brief | An ordered business summary with missing evidence and incomplete coverage identified |

## Data sent to Claude

The plugin contains instructions and a connection to the [Tofu MCP server](https://api.tofu.com/mcp). After you allow access, Claude sends tool requests to Tofu. Tofu returns records from the businesses you own, subject to your role and plan permissions, and Claude uses those responses to answer your questions.

Responses can include business and client contact details, invoice and estimate contents and balances, jobs and visits, team members, notes and price-list entries. Missing or restricted data is identified in the answer.

Tofu's [privacy policy](https://tofu.com/legal/privacy), [terms](https://tofu.com/legal/terms) and [support contacts](https://tofu.com/legal/contacts) are on the Tofu website.

## Disconnect

Disconnect or remove the Tofu Field Service connector in Claude's connector settings.
