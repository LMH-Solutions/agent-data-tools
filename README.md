# LMH Agent Data Tools (MCP server)

Remote MCP server with **11 data tools for AI agents**: web page / PDF to Markdown, SEC EDGAR filings and financials, openFDA and clinical trials, PyPI and npm package health, Hugging Face Hub, Grants.gov, USAspending awards, company dossiers, company contacts, and website change monitoring.

- **Official MCP Registry:** `io.github.LMH-Solutions/agent-data-tools`
- **Transport:** Streamable HTTP (hosted by Apify, nothing to install)
- **Auth:** `Authorization: Bearer <your Apify API token>` (free Apify account)
- **Pricing:** pay per result through Apify (no subscription). Example: web page to Markdown is $0.0015 per page. See each tool's page for its price.

## Endpoint

```
https://mcp.apify.com/?tools=lmhsolutions/web-page-to-markdown-pdf-to-text,lmhsolutions/sec-edgar-filings,lmhsolutions/openfda-intelligence,lmhsolutions/pypi-package-intelligence,lmhsolutions/npm-package-intelligence,lmhsolutions/huggingface-hub-scraper,lmhsolutions/grants-gov-scraper,lmhsolutions/usaspending-federal-awards,lmhsolutions/company-dossier,lmhsolutions/company-contact-extractor,lmhsolutions/website-change-monitor
```

## Where it's listed

- Official MCP Registry: [io.github.LMH-Solutions/agent-data-tools](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.LMH-Solutions/agent-data-tools)
- Glama: [LMH Agent Data Tools](https://glama.ai/mcp/connectors/io.github.LMH-Solutions/agent-data-tools)
- AptLynx: [LMH Agent Data Tools](https://aptlynx.net/servers/io.github.LMH-Solutions/agent-data-tools)
- Apify Store: [lmhsolutions](https://apify.com/lmhsolutions) (each tool also runs on its own, by API or schedule)

## Example prompts

- "Get Apple's last 8 quarters of revenue and net income from SEC EDGAR, plus any Form 4 insider sales this month."
- "List FDA drug recalls for semaglutide in the past year and the recruiting Phase 3 trials."
- "Convert https://example.com/docs and this PDF to clean Markdown for my RAG index."
- "Here are my top 5 search results for 'how to feed a sourdough starter': fetch them and give me one cited Markdown context with [1]-[5] sources." (research mode)
- "Compare downloads, license and last release for the npm packages zod, yup and joi."
- "Find open Grants.gov opportunities for rural broadband closing in the next 60 days."
- "Which companies won the most USAspending contract dollars under NAICS 541512 last fiscal year?"
- "Extract public emails, phone numbers, and LinkedIn profiles for apify.com and linear.app, and MX-verify the emails."

## Tools

Prices are pay-per-result in USD (plus a tiny per-run start fee), charged through your Apify account. Apify's free plan includes monthly platform credit, so you can try every tool without a card. Prices as of December 2026; each Apify page shows the current price.

| Tool | What it returns | Price | Apify page |
|---|---|---|---|
| Web Page to Markdown & PDF | All-in-one HTML, PDF & .docx to Markdown, multi-page site crawl (LLM crawler), research mode, optional Ed25519 signed provenance & opt-in PNG screenshot (`captureScreenshot`, extract mode, 2048 MB memory recommended); failed pages are free | $0.0015 / page ($0.0004 starting Jan 5, 2027), $0.004 / PDF | https://apify.com/lmhsolutions/web-page-to-markdown-pdf-to-text |
| SEC EDGAR | Filings, XBRL financials (revenue, net income, EPS...) and Form 4 insider trades by ticker | $0.003 / result | https://apify.com/lmhsolutions/sec-edgar-filings |
| openFDA | Drug/food/device recalls, FAERS adverse events, drug labels, ClinicalTrials.gov studies | $0.0015 / record | https://apify.com/lmhsolutions/openfda-intelligence |
| PyPI package health | Downloads, versions, license, dependencies and health signals for Python packages | $0.0015 / package | https://apify.com/lmhsolutions/pypi-package-intelligence |
| npm package health | Downloads, versions, license, dependencies and health signals for npm packages | $0.005 / package | https://apify.com/lmhsolutions/npm-package-intelligence |
| Hugging Face Hub | Models, datasets and Spaces with downloads, likes, tags and licenses | $0.003 / result | https://apify.com/lmhsolutions/huggingface-hub-scraper |
| Grants.gov | Federal grant opportunities, deadlines, eligibility and agency contacts | $0.004 / opportunity | https://apify.com/lmhsolutions/grants-gov-scraper |
| USAspending | Federal contract and grant awards by recipient, agency, NAICS or keyword | $0.004 / award | https://apify.com/lmhsolutions/usaspending-federal-awards |
| Company Dossier | Company profile from SEC, UK Companies House and the company website | $0.03 basic, $0.15 full | https://apify.com/lmhsolutions/company-dossier |
| Company Contact Extractor | Public company contact details (emails, phones, socials, address) with opt-in MX email verification (`verifyEmails`); empty & failed sites are free | $0.0009 / site with contacts (+ optional $0.0006 / verified email starting Jan 5, 2027) | https://apify.com/lmhsolutions/company-contact-extractor |
| Website Change Monitor | Page and price change detection with diffs and alerts | $0.003 / check, $0.02 / change | https://apify.com/lmhsolutions/website-change-monitor |

## Connect

### Claude Code (CLI)

```bash
claude mcp add --transport http lmh-agent-data-tools "https://mcp.apify.com/?tools=lmhsolutions/web-page-to-markdown-pdf-to-text,lmhsolutions/sec-edgar-filings,lmhsolutions/openfda-intelligence,lmhsolutions/pypi-package-intelligence,lmhsolutions/npm-package-intelligence,lmhsolutions/huggingface-hub-scraper,lmhsolutions/grants-gov-scraper,lmhsolutions/usaspending-federal-awards,lmhsolutions/company-dossier,lmhsolutions/company-contact-extractor,lmhsolutions/website-change-monitor" --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

### Claude Desktop / Cursor / VS Code (mcp.json style)

```json
{
  "mcpServers": {
    "lmh-agent-data-tools": {
      "url": "https://mcp.apify.com/?tools=lmhsolutions/web-page-to-markdown-pdf-to-text,lmhsolutions/sec-edgar-filings,lmhsolutions/openfda-intelligence,lmhsolutions/pypi-package-intelligence,lmhsolutions/npm-package-intelligence,lmhsolutions/huggingface-hub-scraper,lmhsolutions/grants-gov-scraper,lmhsolutions/usaspending-federal-awards,lmhsolutions/company-dossier,lmhsolutions/company-contact-extractor,lmhsolutions/website-change-monitor",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

### Clients that only support stdio

```json
{
  "mcpServers": {
    "lmh-agent-data-tools": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.apify.com/?tools=lmhsolutions/web-page-to-markdown-pdf-to-text,lmhsolutions/sec-edgar-filings,lmhsolutions/openfda-intelligence,lmhsolutions/pypi-package-intelligence,lmhsolutions/npm-package-intelligence,lmhsolutions/huggingface-hub-scraper,lmhsolutions/grants-gov-scraper,lmhsolutions/usaspending-federal-awards,lmhsolutions/company-dossier,lmhsolutions/company-contact-extractor,lmhsolutions/website-change-monitor", "--header", "Authorization: Bearer YOUR_APIFY_TOKEN"]
    }
  }
}
```

### Use just one tool

Want a smaller tool list in your client? Put only the tools you need in `tools=`, comma-separated:

```
https://mcp.apify.com/?tools=lmhsolutions/sec-edgar-filings
https://mcp.apify.com/?tools=lmhsolutions/web-page-to-markdown-pdf-to-text,lmhsolutions/pypi-package-intelligence
```

New to Apify? [Create a free Apify account](https://apify.com?fpr=mh5sz5) (affiliate link: LMH Solutions may earn a commission at no cost to you). Then get a token at https://console.apify.com/settings/integrations.

## About

Built and maintained by LMH Solutions (https://apify.com/lmhsolutions). Issues and requests: open a GitHub issue in this repo.

License: MIT (this README and config). The tools run on Apify under the Apify terms.
