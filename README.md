<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Pablo Ian Laurino - Automation, Security and Full-Stack Systems Engineer">
</p>

# Pablo Ian Laurino: Production Automation, Security & Data Tools for Developers and Teams

I build zero-credentials security auditors, browserless Apify data actors, n8n reliability blueprints, and self-hosted webhook infrastructure for engineering teams, SaaS founders, and automation agencies. Every browser tool runs locally with zero uploads (`connect-src 'none'`), and every paid cloud actor or kit is backed by automated test suites and transparent pricing.

- **Try Now (Free 24-Tool Dev Hub):** [https://pabloian92.github.io/dev-automation-tools-hub/](https://pabloian92.github.io/dev-automation-tools-hub/)
- **Apify Store Creator Profile (Pay-Per-Event Actors):** [https://apify.com/pabloian92](https://apify.com/pabloian92)
- **Production Kits & API Licenses (Gumroad):** `$19/mo` to `$99` one-time, MIT License
- **Core Stack:** Python, FastAPI, Node.js, TypeScript, React, Next.js, PostgreSQL, Supabase, Docker, n8n, MikroTik RouterOS

## Free Browser Tools & Chrome Extension (Local-First, Zero-Credentials)

Every tool below runs 100% client-side with strict CSP (`connect-src 'none'`), read-only execution, and no data stored on external servers:

| Tool (Free & Open-Source) | What It Audits or Extracts Locally | CI Action / Pro Kit & Cloud Actor |
| :--- | :--- | :--- |
| **[24-Tool Dev Automation Hub](https://pabloian92.github.io/dev-automation-tools-hub/)** | HMAC verifiers, Supabase RLS builders, MCP/RAG cost calculators, MikroTik hardening scripts | [GitHub Repo](https://github.com/PabloIan92/dev-automation-tools-hub) (6 tests passing) |
| **[LLM Markdown & Table Clipper](https://pabloian92.github.io/page-to-llm-markdown-clipper/)** | Manifest V3 Chrome extension: webpage to clean Markdown, CSV/JSON tables, token count & RAG chunks | [Release v1.0.0 ZIP](https://github.com/PabloIan92/page-to-llm-markdown-clipper/releases/latest) · [Pro Key ($29)](https://pablian.gumroad.com/l/voenjr) |
| **[Supabase RLS Guard](https://pabloian92.github.io/supabase-rls-auditor/)** | Missing Row Level Security, `USING (true)` policies, `SECURITY DEFINER` search_path risks, leaked keys | `uses: PabloIan92/supabase-rls-auditor@v1` · [Pro CI Pack ($49)](https://pablian.gumroad.com/l/scdaox) · [Apify MCP](https://apify.com/pabloian92/mcp-supabase-rls-auditor) |
| **[n8n Production Readiness Auditor](https://pabloian92.github.io/n8n-production-blueprints/)** | Unauthenticated webhooks, missing DLQ/retries/timeouts, graph loops, monthly lead-loss ROI calculator | `uses: PabloIan92/n8n-production-blueprints@v1` · [DLQ Shield ($99)](https://pablian.gumroad.com/l/dtczmd) · [Apify MCP](https://apify.com/pabloian92/mcp-n8n-reliability-auditor) |
| **[n8n AI & Revenue Catalog](https://pabloian92.github.io/n8n-ai-revenue-workflows/)** | 2 free importable n8n v1 starter workflows + interactive 12-workflow ROI calculator | [Full 12-Workflow Pack ($39)](https://pablian.gumroad.com/l/zvzqmv) · [Repo](https://github.com/PabloIan92/n8n-ai-revenue-workflows) |
| **[MikroTik RouterOS Security Auditor](https://pabloian92.github.io/isp-network-monitor/)** | Open DNS amplification, exposed Winbox/SSH/API, public SNMP, missing WAN drops + safe-mode `.rsc` patch | [Apify MCP ($0.05/audit)](https://apify.com/pabloian92/mcp-isp-network-auditor) · [Repo](https://github.com/PabloIan92/isp-network-monitor) |
| **[Webhook DLQ & Idempotency Lab](https://pabloian92.github.io/webhook-dlq-shield/)** | Stripe/GHL/Shopify/n8n payload audit, SHA-256 idempotency key, outage backoff simulator | [Webhook DLQ Shield ($99)](https://pablian.gumroad.com/l/dtczmd) · [FastAPI Repo](https://github.com/PabloIan92/webhook-dlq-shield) |
| **[PDF Table Formatter](https://pabloian92.github.io/pdf-table-extractor/)** | Client-side table normalizer to JSON, RFC-4180 CSV & LLM Markdown + Apify batch builder | [Apify PDF Extractor ($0.01/PDF)](https://apify.com/pabloian92/pdf-table-extractor) · [Repo](https://github.com/PabloIan92/pdf-table-extractor) |

## Quickstart: Run Locally or via CLI in 30 Seconds

Audit any Supabase project for RLS bypasses with zero external dependencies, or call a hosted Pay-Per-Event Apify Actor directly:

```bash
# 1. Local zero-dependency Supabase RLS scan (Python 3.11+)
git clone https://github.com/PabloIan92/supabase-rls-auditor.git
cd supabase-rls-auditor && python3 -m auditor ./your-project --format json

# 2. Run hosted PDF Table Extractor on Apify ($0.01 per PDF, $0 on errors)
apify call pabloian92/pdf-table-extractor --input '{"pdfUrls":["https://raw.githubusercontent.com/PabloIan92/pdf-table-extractor/main/examples/sample-quarterly-financials.pdf"]}'
```

Sample verified JSON output from `supabase-rls-auditor`:

```json
{
  "summary": { "total": 1, "critical": 1, "high": 0 },
  "findings": [
    {
      "rule_id": "RLS-001",
      "severity": "CRITICAL",
      "title": "Public table has RLS disabled",
      "file": "001_init.sql",
      "line": 1,
      "fix": "ALTER TABLE public.orders ENABLE ROW LEVEL SECURITY;"
    }
  ]
}
```

## Apify Store Actors (Browserless, SSRF-Hardened, Pay-Per-Event)

All actors run browserless with strict per-hop SSRF validation and charge `$0` on failed runs:

| Actor | What It Extracts / Audits | Verified Benchmark | Transparent PPE Pricing |
| :--- | :--- | :--- | :--- |
| **[RSS & News Multi-Feed Aggregator](https://apify.com/pabloian92/rss-news-llm-aggregator)** | XXE-safe RSS 2.0, Atom & JSON Feeds to deduped Markdown/JSON for RAG | 30 items in 4.6s · 41 tests | `$0.002/feed` (`$2 / 1,000 feeds`) |
| **[WooCommerce Store Product Scraper](https://apify.com/pabloian92/woocommerce-store-product-scraper)** | Normalized pricing, discounts, stock, SKUs & 30+ WP plugins | 20 products in 2.3s · 10 tests | `$0.001/product` (`$1 / 1,000`) |
| **[Shopify Store & Product Scraper](https://apify.com/pabloian92/shopify-store-product-scraper)** | Catalog pricing, discounts, variant SKUs, public emails & 25+ apps | 10 products in 3.1s · 5 tests | `$0.001/product` (`$1 / 1,000`) |
| **[PDF Table Extractor](https://apify.com/pabloian92/pdf-table-extractor)** | Public PDF tables to JSON records, RFC-4180 CSV & Markdown | 3 tables / 21 rows in 7.8s · 8 tests | `$0.01/PDF` (`$0` on errors) |
| **[B2B Contact & Tech Stack Enricher](https://apify.com/pabloian92/b2b-contact-tech-enricher)** | Public business emails, phones, JSON-LD, 35+ tech signals & DNS MX/SPF | 3 domains in 2.8s · 7 tests | `$0.005/domain` (`$5 / 1,000`) |
| **[MCP Network, n8n, Supabase & Webhook Auditors](https://apify.com/pabloian92)** | 4 hosted Apify Standby MCP servers for Cursor, Claude & Windsurf | 100% deterministic rule checks | `$0.03` to `$0.05/audit` |

## Production Kits & Subscriptions (Gumroad, Instant Download)

| Kit / Subscription | What Is Included | Pricing & License |
| :--- | :--- | :--- |
| **[Webhook DLQ Shield](https://pablian.gumroad.com/l/dtczmd)** | FastAPI + SQLite WAL webhook intake, SHA-256 dedupe, exponential replay & Telegram/Slack alerts (7 tests) | `$99` one-time (`$499` 72h DFY) · MIT License |
| **[Supabase RLS Auditor Pro](https://pablian.gumroad.com/l/scdaox)** | CI guardrails, multi-tenant RLS migration templates & automated audit scripts | `$49` one-time · MIT License |
| **[n8n AI & Revenue 12-Workflow Pack](https://pablian.gumroad.com/l/zvzqmv)** | 12 importable n8n v1 JSON workflows with retry/backoff, DLQ & Python validator (12 checks passing) | `$39` one-time · MIT License |
| **[Sovereign AI Mesh & Grand Council Kit](https://pablian.gumroad.com/l/smojj)** | Zero-dependency Python multi-provider circuit-breaker router, 4-Chair consensus & SHA-256 vault (9 tests) | `$39` one-time · MIT License |
| **[MCP Server Launch Kit v1](https://pablian.gumroad.com/l/voenjr)** | Node.js & Python Streamable HTTP MCP templates, fail-closed SSRF guard, registry configs & CLI (11 tests) | `$29` one-time · MIT License |
| **[NetOps & MCP Audit API Pro](https://pablian.gumroad.com/l/loollg)** | Stateless HTTP API (`5,000 req/hr`) for Supabase SQL, n8n, CIDR & MCP manifest audits (54 tests) | `$19/month` · Cancel anytime |

## Selected Open-Source Repositories

- **[webhook-dlq-shield](https://github.com/PabloIan92/webhook-dlq-shield):** Zero-loss FastAPI webhook intake, SHA-256 deduplication, SQLite WAL DLQ, and automatic backoff replay.
- **[supabase-rls-auditor](https://github.com/PabloIan92/supabase-rls-auditor):** Zero-dependency Python CLI, GitHub Action, and in-browser scanner for Postgres RLS & `SECURITY DEFINER` bugs.
- **[n8n-production-blueprints](https://github.com/PabloIan92/n8n-production-blueprints):** Production n8n workflows, GitHub Action CI gate, and local browser readiness scanner.
- **[isp-network-monitor](https://github.com/PabloIan92/isp-network-monitor):** Multi-vendor ISP/WISP monitoring dashboard (MikroTik, AirControl, Netonix, EdgeSwitch, SwOS, OLTCloud) + client-side RouterOS auditor.
- **[customerservice-sales-bot-skill](https://github.com/PabloIan92/customerservice-sales-bot-skill):** Self-hosted n8n + Chatwoot automation wired to WhatsApp Business Cloud API, Telegram, and web channels.
- **[gas-pos-inventory-saas](https://github.com/PabloIan92/gas-pos-inventory-saas):** Zero-subscription point-of-sale and inventory toolkit built on Google Apps Script.

## Experience & Certifications

- **Automation & Full-Stack Systems Engineer:** Remote, international contracts (Jul 2023 - Present).
- **Technical & NOC Operations Lead:** Regional ISP serving 6,000 subscribers (Nov 2019 - Present).
- **AI Training Contributor:** Outlier, remote freelance (Feb 2024 - Apr 2025).
- **Certifications:** MikroTik Certified Network Associate (MTCNA) · UniFi Full Stack, Routing/Switching/Cybersecurity & Wireless · HackerRank (Software Engineer, React, SQL Advanced, JS Intermediate, Python Basic).

## Security, Privacy & FAQ

### Do any of the free browser tools upload my SQL, workflows, or router configs?
No. Every browser tool on `pabloian92.github.io` enforces a strict Content Security Policy with `connect-src 'none'`. All parsing, HMAC checks, and rule audits run locally inside your browser tab with zero credentials and no data stored.

### How are the Apify Actors billed and secured?
Every Apify Actor uses transparent Pay-Per-Event pricing (`$0.001` to `$0.05` per successful unit) with `$0` charged on failures. All outbound HTTP fetches enforce fail-closed SSRF guards blocking private networks, loopback addresses, and cloud metadata endpoints.

### Can I use the Gumroad kits in commercial or client projects?
Yes. Every downloadable code/workflow kit ships under the MIT License for unlimited personal, internal, and client deployments, with zero vendor lock-in and zero telemetry.

## Contact

[LinkedIn](https://linkedin.com/in/pablo-ian-laurino-263aa5145) · `pabloianlaurino@gmail.com`
