<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Pablo Ian Laurino — Automation & Full-Stack Developer, working remotely">
</p>

I build production-oriented tools for ISP and operational teams — scheduling platforms, inventory systems, monitoring dashboards, and WhatsApp/CRM automations. 15+ years across technical support, ISP operations, and team leadership, with hands-on freelance development since 2023. Self-taught, project-driven — the repos below show the range better than a resume does.

- 🌐 Working remotely, available for international contracts
- 🛠️ Python · FastAPI · Flask · JavaScript/TypeScript · React · Next.js
- 🗄️ PostgreSQL · Supabase · MongoDB · SQLite · Docker · GitHub Actions · Vercel
- 🔌 REST APIs, Webhooks, n8n, Botmaker, Google Apps Script, Chatwoot workflows
- 🤖 Chatbots on WhatsApp Business Platform (Meta Cloud API), Telegram, and web widgets
- 📡 ISP operations: MikroTik RouterOS, UniFi, NOC monitoring, PPPoE, QoS, DHCP, NAT

## Free Interactive Security & Reliability Tools (100% Client-Side · CSP Locked)

| Tool (Zero Upload) | What It Audits Locally | CI / AI Agent & Production Kits |
| :--- | :--- | :--- |
| **[Supabase RLS Guard](https://pabloian92.github.io/supabase-rls-auditor/)** | Missing Row Level Security, `USING (true)` policies, `SECURITY DEFINER` search_path hijacks, leaked keys | `uses: PabloIan92/supabase-rls-auditor@v1` · [Pro CI Kit ($49)](https://pablian.gumroad.com/l/scdaox) · [Apify MCP](https://apify.com/pabloian92/mcp-supabase-rls-auditor) |
| **[n8n Production Readiness Auditor](https://pabloian92.github.io/n8n-production-blueprints/)** | Unauthenticated webhooks, missing DLQ/retries/timeouts, graph cycles, silent lead-loss ROI calculator | `uses: PabloIan92/n8n-production-blueprints@v1` · [DLQ Shield ($99)](https://pablian.gumroad.com/l/dtczmd) · [Apify MCP](https://apify.com/pabloian92/mcp-n8n-reliability-auditor) |
| **[MikroTik RouterOS Security Auditor](https://pabloian92.github.io/isp-network-monitor/)** | Open DNS DDoS amplification, exposed Winbox/SSH/API, public SNMP, missing WAN drops + safe-mode `.rsc` patch | [Apify MCP ($0.05/audit)](https://apify.com/pabloian92/mcp-isp-network-auditor) · [Multi-Vendor NOC Repo](https://github.com/PabloIan92/isp-network-monitor) |
| **[Webhook DLQ & Idempotency Lab](https://pabloian92.github.io/webhook-dlq-shield/)** | Stripe/GHL/Shopify/n8n payload audit, SHA-256 idempotency key, outage backoff simulator + HMAC guards | [Webhook DLQ Shield ($99/$499 DFY)](https://pablian.gumroad.com/l/dtczmd) · [FastAPI Repo](https://github.com/PabloIan92/webhook-dlq-shield) |
| **[PDF Table Formatter & Batch Builder](https://pabloian92.github.io/pdf-table-extractor/)** | Client-side PDF/CSV/TSV table normalizer to JSON, RFC-4180 CSV & LLM Markdown + Apify batch snippet builder | [Apify PDF Extractor ($0.01/PDF)](https://apify.com/pabloian92/pdf-table-extractor) · [Repo](https://github.com/PabloIan92/pdf-table-extractor) |

## Apify Store Data, E-Commerce & AI/RAG Actors (Browserless · Pay-Per-Event)

- **[RSS & News Multi-Feed Aggregator for AI/RAG](https://apify.com/pabloian92/rss-news-llm-aggregator)** — XXE-safe RSS 2.0, Atom 1.0 & JSON Feed aggregator with HTML auto-discovery, SHA-256 deduplication, keyword filtering, and LLM/RAG-ready Markdown (`$2 / 1,000 feeds`, `$0` on failures, [Repo](https://github.com/PabloIan92/rss-news-llm-aggregator)).
- **[WooCommerce Store Product & Pricing Scraper](https://apify.com/pabloian92/woocommerce-store-product-scraper)** — Fast 2.3s browserless WooCommerce Store API + JSON-LD/sitemap scraper extracting normalized pricing, discounts, stock, SKUs, and 30+ WordPress plugins (`$1 / 1,000 products`, [Repo](https://github.com/PabloIan92/woocommerce-store-product-scraper)).
- **[PDF Table Extractor to JSON, CSV & Markdown](https://apify.com/pabloian92/pdf-table-extractor)** — Browserless MuPDF table extraction from public PDFs into normalized JSON records, RFC-4180 CSV, and LLM-ready Markdown with strict per-hop SSRF defense (`$0.01 / PDF`, `$0` on failures, [Repo](https://github.com/PabloIan92/pdf-table-extractor)).
- **[B2B Website Contact, Email & Tech Stack Enricher](https://apify.com/pabloian92/b2b-contact-tech-enricher)** — Extracts publicly displayed business emails, normalized phones, social profiles, JSON-LD company metadata, 35+ tech stack tools, and DNS MX/SPF/DMARC email provider (`$5 / 1,000 domains`, [Repo](https://github.com/PabloIan92/b2b-contact-tech-enricher)).
- **[Shopify Store & Product Intelligence Scraper](https://apify.com/pabloian92/shopify-store-product-scraper)** — Fast browserless Shopify catalog & collection scraper extracting normalized pricing, discounts, stock availability, variant SKUs, public store emails, and 25+ installed Shopify apps (`$1 / 1,000 products`, [Repo](https://github.com/PabloIan92/shopify-store-product-scraper)).

## Production Kits & Subscriptions (Gumroad · Instant Download / License Key)

- **[NetOps & MCP Audit API Gateway — Pro License ($19/mo)](https://pablian.gumroad.com/l/loollg)** — 5,000 req/hr API access covering Supabase SQL RLS, n8n reliability, IPv4/CIDR planning, and MCP manifest security auditing.
- **[MCP Server Launch Kit v1 ($29)](https://pablian.gumroad.com/l/voenjr)** — Zero-dependency Node.js & Python Streamable HTTP MCP boilerplates, fail-closed SSRF guards, Apify PPE `.actor/` templates, `server.json`/`smithery.yaml`/`glama.json`, and manifest checker CLI.
- **[Sovereign AI Mesh & Grand Council Kit v1 ($39)](https://pablian.gumroad.com/l/smojj)** — Cascading multi-provider LLM router with circuit breaker, 4-Chair consensus orchestrator, and SHA-256 cloud-edge vault scripts.

## Selected projects

- **[webhook-dlq-shield](https://github.com/PabloIan92/webhook-dlq-shield)** — Zero-loss FastAPI webhook intake, SHA-256 deduplication, SQLite WAL dead-letter queue, automatic exponential-backoff replay, and Telegram/Slack alerts ([Packaged Blueprint](https://pablian.gumroad.com/l/dtczmd)).
- **[n8n-production-blueprints](https://github.com/PabloIan92/n8n-production-blueprints)** — Production n8n workflows (WhatsApp 8s Redis debouncer + Chatwoot, WISP/MikroTik outage triage, Zero-Loss Lead DLQ, and n8n Creator Hub templates).
- **[mcp-isp-network-auditor](https://github.com/PabloIan92/mcp-isp-network-auditor)** — Apify Standby MCP Server for MikroTik RouterOS security audits, IPv4/CIDR overlap checks, and self-hosted vs SaaS ROI analysis (Node.js + Docker).
- **[Fiakto](https://github.com/PabloIan92/Fiakto)** — Marketplace built with Next.js and Firebase.
- **[sacabollos-aguila-blanca](https://github.com/PabloIan92/sacabollos-aguila-blanca)** — Operational app for an auto body shop, with photo uploads and Supabase backend.
- **[isp-network-monitor](https://github.com/PabloIan92/isp-network-monitor)** — Multi-vendor monitoring dashboard unifying MikroTik, AirControl, Netonix, EdgeSwitch, SwOS, and OLTCloud into one operational view (Python, Flask, SQLite, systemd).
- **[customerservice-sales-bot-skill](https://github.com/PabloIan92/customerservice-sales-bot-skill)** — Self-hosted customer service + sales chatbot on n8n and Chatwoot, wired to the WhatsApp Business Platform (Meta Cloud API), Telegram, and web/email channels, including migrating a WhatsApp number off a BSP and safely editing a live automation workflow through its API.
- **[gas-pos-inventory-saas](https://github.com/PabloIan92/gas-pos-inventory-saas)** — Point-of-sale and inventory SaaS built on Google Apps Script.

Also built (private, mentioned for context):
- **ISPcalendar** — multi-company field operations platform (React, FastAPI, MongoDB) with mobile assignments, GPS, trips/pauses, absences, dashboards, and roles.
- **StockControl** — sales and inventory platform (Next.js 14, TypeScript, Supabase) modernized from a Google Apps Script/Sheets workflow into a typed full-stack app with auth, SQL migrations, and transactional APIs.

## Experience

- **Automation & Freelance Developer** — Self-employed · Remote · Jul 2023–Present
- **Technical & NOC Operations Lead** — Regional ISP (6,000 subscribers) · Nov 2019–Present
- **AI Training Contributor** — Outlier · Freelance · Remote · Feb 2024–Apr 2025

## Certifications

MikroTik Certified Network Associate (MTCNA) · UniFi Professional Certifications (Full Stack; Routing, Switching & Cybersecurity; Wireless) · HackerRank: Software Engineer, Frontend Developer (React), SQL Advanced, JavaScript Intermediate, Python Basic

## Get in touch

[LinkedIn](https://linkedin.com/in/pablo-ian-laurino-263aa5145) · pabloianlaurino@gmail.com
