# FairMailer

Build receipts, sign-in codes and account notifications with [FairMailer](https://fairmailer.com). Use the [transactional email API](https://fairmailer.com/email-api) from your backend or [try the Salesforce email builder](https://fairmailer.com/integrations/salesforce/demo) with sample records.

- Resend-compatible REST API (`POST https://fairmailer.com/v1/emails`)
- Zero-dependency Node.js/TypeScript and Python SDKs
- Local SMTP relay bridge (`npx fairmailer-smtp`) and MCP server (`npx fairmailer-mcp`)
- AI agent plugins for Claude Code, Codex, and Gemini CLI
- [Salesforce installation guide](https://fairmailer.com/integrations/salesforce) for the open-source 2GP Unlocked Package

## Public Repositories

| Repository | Description | Install / Entry Point |
| --- | --- | --- |
| [fairmailer-node](https://github.com/fairmailer/fairmailer-node) | Official zero-dependency Node.js & TypeScript SDK | `npm install fairmailer` |
| [fairmailer-python](https://github.com/fairmailer/fairmailer-python) | Official zero-dependency Python SDK (Python 3.9+) | `pip install fairmailer` |
| [fairmailer-mcp](https://github.com/fairmailer/fairmailer-mcp) | Official MCP server (26 tools) + Docker image for Glama | `npx -y fairmailer-mcp` |
| [fairmailer-smtp](https://github.com/fairmailer/fairmailer-smtp) | Local / sidecar SMTP-to-HTTP relay bridge | `npx fairmailer-smtp` |
| [fairmailer-ai-agents](https://github.com/fairmailer/fairmailer-ai-agents) | Claude Code, Codex, and Gemini CLI plugins + multi-language examples | `claude plugin marketplace add fairmailer/fairmailer-ai-agents` |
| [fairmailer-salesforce](https://github.com/fairmailer/fairmailer-salesforce) | MIT-licensed Salesforce 2GP Unlocked Package (v1.5: `04tgK000000jjFVQAY`) | Flow Action + Apex Helper |

### Salesforce Per-Org Plans (Unlimited Users, Free Sandbox)

- **Nonprofit 501(c)(3):** `$49/org/mo` (30,000 managed emails/mo)
- **Founding 20:** `$79/org/mo` locked for life (100,000/mo, 24h SLA, free `$1,500` 48h setup)
- **Starter:** `$99/org/mo` (30,000/mo, 48h SLA) · **Growth:** `$179/org/mo` (100,000/mo, 24h SLA) · **Scale:** `$349/org/mo` (250,000/mo, 8h SLA)
- [Compare Salesforce plans](https://fairmailer.com/pricing) · [Compare vs MassMailer](https://fairmailer.com/compare/massmailer) · [Quote PDF from Flow](https://fairmailer.com/integrations/salesforce/send-quote-pdf)

## Transactional email API pricing

Each recipient counts toward the monthly allowance, including CC and BCC. Sends pause at the limit with **$0 automatic overage fees**. Live sending requires a verified domain and a live API key.

| API plan | Monthly price (USD) | Monthly recipients | Delivery logs |
| --- | ---: | ---: | ---: |
| Free | $0 for 60 days from signup | 3,000 (up to 100/day) | 1 day |
| Starter | $15 | 50,000 | 7 days |
| Growth | $39 | 150,000 | 14 days |
| Scale | $89 | 300,000 | 30 days |

[Compare API plans](https://fairmailer.com/email-api#pricing) or [estimate costs for a traffic spike](https://fairmailer.com/tools/email-cost-calculator). [Salesforce pricing](https://fairmailer.com/pricing) is per org.

## Free Deliverability Tools (No Signup Required)

- **DNS / SPF / DMARC Checker:** https://fairmailer.com/tools/dns-check
- **Salesforce 10-Lookup SPF Generator:** https://fairmailer.com/tools/spf-generator
- **Transactional Email Cost Calculator:** https://fairmailer.com/tools/email-cost-calculator
- **Documentation & OpenAPI 3.1:** https://fairmailer.com/docs
- **Machine-Readable Guides & Feed:** [llms.txt](https://fairmailer.com/llms.txt) · [llms-full.txt](https://fairmailer.com/llms-full.txt) · [Atom feed](https://fairmailer.com/feed.xml)

## Scope & Compliance

- Use the transactional API for expected messages such as sign-in codes, receipts and account updates. Salesforce marketing campaigns require separate approval and opt-in. Cold outreach is prohibited.
- **Compliance status:** FairMailer does **not** hold HIPAA BAA, PCI DSS, FINRA 4511 WORM, HECVAT, or SOC 2 Type II certifications today.
- **Parent brand:** Part of [Solutions for CRM](https://solutionsforcrm.com/) — overview at https://solutionsforcrm.com/fairmailer.
- **Security:** See [SECURITY.md](https://github.com/fairmailer/.github/blob/main/SECURITY.md) or https://fairmailer.com/.well-known/security.txt.
