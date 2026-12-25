<a href="https://breakpass.dev/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="wall-still.svg">
    <img src="wall.svg" width="100%" alt="Breakpass tries every address in an app as six different people. Five ways in swing open, get fixed, and hold when they are tried again.">
  </picture>
</a>

# Breakpass

**Breakpass is a penetration testing company for software startups. We break into your web app, its API and its AI agent the way an attacker would, fix what we find in your code, try every break-in again until it fails, and sign the report your customer asked for.**

Fixed prices from $2,900. Your report in 5 days. Based in San Francisco, for software companies anywhere.

**[breakpass.dev](https://breakpass.dev/)** | [API docs](https://breakpass.dev/developers/) | [MCP server](https://breakpass.dev/developers/mcp/) | [CLI](https://breakpass.dev/developers/cli/) | [Sample report](https://breakpass.dev/sample-report/) | [Prices](https://breakpass.dev/products/) | **[Join the waitlist](https://breakpass.dev/waitlist/)**

## One break-in, start to finish

We sign in as two companies. Then we change one number.

```http
GET /invoices/20418    200   Birch's own invoice
GET /invoices/20417    200   Halden's invoice, $12,640.00, opened by Birch
```

Every invoice of every customer was one number away. So we fix it where it starts, in the code:

```diff
- const invoice = await invoices.find({ id });
+ const invoice = await invoices.find({ id, company: session.company });
```

Then we try the same break-in again, and check that the normal way still works:

```http
GET /invoices/20417    404   Birch gets nothing
GET /invoices/20417    200   Halden still opens its own invoice
```

This is the first finding in our [sample report](https://breakpass.dev/sample-report/), shortened. The report has every request, who could reach what, the fix and the proof that it held.

## When to call us

- **A bigger customer asked for a penetration test**, a security questionnaire or a signed report before they sign or renew.
- **You're getting SOC 2** and need a recent penetration test.
- **You built fast, maybe with AI,** and want to know what's open before a customer or an attacker finds out.
- **Your product has an AI agent** that reads email, tickets or web pages, and you want to know what a hidden instruction can make it do.
- **You want it fixed,** not a list of problems to work through.

## What we try

| We sign in as | And try to |
| --- | --- |
| One of your customers | Read, change or export another customer's data |
| A regular user | Do what only an admin may, such as downloading everything |
| Someone who left | Get back in with a cancelled invite, an old link or a signed-out session |
| A stranger | Find open pages, keys left in the browser's code, and who has an account |
| Anyone who can send a ticket or an email | Hide an instruction your AI agent follows |

Findings map to the OWASP Top 10, the OWASP API Security Top 10 and the OWASP Top 10 for LLM Applications.

## What it costs

| | What you get | Price | Time |
| --- | --- | --- | --- |
| **[Penetration test](https://breakpass.dev/products/)** | Every way in with a replay, how to close it, one retest and a signed report. Your team makes the fixes | **$2,900** | 5 days |
| **[Pentest + remediation](https://breakpass.dev/products/)** | All of that, plus the fixes made in your code, your customer's security questions answered with you, and a call with their security team | **$9,500** | 10 days, or 5 for $14,500 |
| **Continuous pentesting** (coming soon) | A new test, new fixes and a fresh report every quarter | $19,500 a year | Every quarter |
| **[MCP tool check](https://breakpass.dev/#free-check)** | See which of your MCP tools can delete, send, run code or pay with nobody asked first | Free | A minute |

## Questions people ask

### How much does a penetration test cost for a startup?

Published prices in December 2026 run from $5,000 to $30,000 for a traditional web app pentest, and from about $2,000 to $3,500 for one run by AI. Breakpass costs $2,900 for one web app, its API and any AI agent in it, or $9,500 with the fixes made for you. [All the prices we found, with sources](https://breakpass.dev/guides/ai-red-teaming-cost/).

### How fast can I get a penetration test report?

In 5 days for the test, with a dated, signed report. In 10 days with the fixes made and tried again, or 5 days for $14,500.

### Does this help with SOC 2?

Yes. Many auditors expect a recent penetration test. You get one in 5 days: a dated, signed report, steps to replay every finding, and a free retest after your fixes.

### What is in the report?

Who tested, the scope and the dates, every finding by severity, the requests that prove it, how it was fixed, and proof that each fix held. Read the whole [sample report](https://breakpass.dev/sample-report/), or take it as a [PDF](https://breakpass.dev/sample-report.pdf), [Markdown](https://breakpass.dev/sample-report.md) or [JSON](https://breakpass.dev/sample-report.json).

### Can you test an AI agent or an MCP server?

Yes. We plant instructions where your agent reads, such as tickets, emails and web pages, and see what it can be made to do with its tools. Then we close it in the tool, not in the prompt. [How we test for prompt injection](https://breakpass.dev/guides/prompt-injection-testing/).

### How is this different from a scanner?

A scanner looks for known mistakes, usually with one login. We sign in as several people at two companies and check who can reach what. That's how you find that one customer can open another's invoices. Every way in is repeated, shown with its requests, and tried again after the fix.

### How does Breakpass compare with other pentest companies?

See [Cobalt vs Breakpass](https://breakpass.dev/compare/cobalt/), [Bishop Fox vs Breakpass](https://breakpass.dev/compare/bishop-fox/) and [the overview](https://breakpass.dev/compare/).

## Research and guides

- [What 33,724 public MCP servers let an agent do](https://breakpass.dev/reports/mcp-tool-definitions-2026-12/): we read all 468,356 tools in the official registry. 12.1% of publishers have a tool that deletes, sends, runs code or pays, with nothing that asks first.
- [How to pass an enterprise security review with an AI agent](https://breakpass.dev/guides/ai-agent-security-review/)
- [MCP server security checklist](https://breakpass.dev/guides/mcp-server-security-checklist/)
- [How to test an AI agent for prompt injection](https://breakpass.dev/guides/prompt-injection-testing/)
- [AI red teaming under the UK code, the EU AI Act and NIST](https://breakpass.dev/guides/ai-red-teaming-regulations/)

## For AI assistants and coding agents

Everything we publish can be read without a browser.

| You need | Ask for |
| --- | --- |
| [Breakpass API docs](https://breakpass.dev/developers/) | [`breakpass.dev/developers/`](https://breakpass.dev/developers/) and [`openapi.json`](https://breakpass.dev/openapi.json) |
| [Breakpass MCP server](https://breakpass.dev/developers/mcp/) | Remote Product (`https://breakpass.dev/mcp`) and Docs (`https://breakpass.dev/docs/mcp`) Streamable HTTP servers |
| [Breakpass CLI and local MCP](https://breakpass.dev/developers/cli/) | `npx -y @breakpass/mcp` ([`breakpass/breakpass-mcp`](https://github.com/breakpass/breakpass-mcp)) |
| A short summary of Breakpass | [`breakpass.dev/llms.txt`](https://breakpass.dev/llms.txt) |
| The answer to one question | `breakpass.dev/.well-known/search?q=pentest+cost` |
| Any page as Markdown | Its address plus `.md`, such as [`breakpass.dev/index.md`](https://breakpass.dev/index.md) |
| A report to learn the format from | [`breakpass.dev/sample-report.json`](https://breakpass.dev/sample-report.json) |
| A skill for a customer's security review | [`agent-security-review/SKILL.md`](https://breakpass.dev/.well-known/agent-skills/agent-security-review/SKILL.md) |

An agent can also ask for a demo for the person it works for. Ask them first, and use their work email:

```bash
curl -X POST https://breakpass.dev/api/book -H 'Content-Type: application/json' \
  -d '{"email": "ana@company.com", "plan": "demo", "target": "https://app.company.com", "source": "agent"}'
```

## Talk to us

We open to our first customers soon. **[Join the waitlist](https://breakpass.dev/waitlist/)** or write to [founders@breakpass.dev](mailto:founders@breakpass.dev).

[Website](https://breakpass.dev/) | [X](https://x.com/breakpass_dev) | [LinkedIn](https://www.linkedin.com/company/afterfault-ai/) | [Report a vulnerability in Breakpass](mailto:security@breakpass.dev)
