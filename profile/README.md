<p align="center">
  <a href="https://shipbastion.com/">
    <img src="https://raw.githubusercontent.com/shipbastion/.github/main/assets/shipbastion-hero.png" alt="ShipBastion — One 15-Second Pre-Launch Audit Before You Ship" width="100%" />
  </a>
</p>

<h2 align="center">ShipBastion · Pre-Launch Security, Email Auth & AI Search Audits</h2>

<p align="center">
  <a href="https://shipbastion.com"><strong>Website</strong></a> ·
  <a href="https://shipbastion.com/benchmarks/100-indie-apps"><strong>100-App Benchmark</strong></a> ·
  <a href="https://www.youtube.com/@ShipBastion"><strong>YouTube Tutorials</strong></a> ·
  <a href="https://x.com/ShipBastion"><strong>X (@ShipBastion)</strong></a> ·
  <a href="https://shipbastion.com/docs"><strong>Docs & API</strong></a>
</p>

<p align="center">
  <a href="https://shipbastion.com/scan?url=shipbastion.com"><img src="https://shipbastion.com/v1/badge/shipbastion.com.svg" alt="ShipBastion Live Grade" /></a>
</p>

One 30-second passive, read-only audit across all **4 production launch pillars** (zero signup, zero intrusive fuzzing):
- **Web Security & JS Bundle Leaks**: Exposed client secrets (`sk_live_`, `service_role`, `NEXT_PUBLIC_`/`VITE_`), public `.js.map` SourceMaps, passive Supabase/Firebase RLS checks, HTTP headers (`HSTS`, `CSP`, `XFO`, `XCTO`), and TLS 443.
- **Email Deliverability (DMARC / SPF / DKIM)**: Recursive 10-lookup SPF flattener, DKIM alignment, enforcing `_dmarc`, and 20+ live DNSBL blacklists.
- **AI Search / GEO Readiness**: `OAI-SearchBot`, `PerplexityBot`, and `Claude-SearchBot` crawlability, WAF over-blocking detection, `/llms.txt` validation, and JSON-LD entity signals.
- **Actionable Exports**: 6-file tailored Fix Pack (`vercel.json`, `Caddyfile`, `nginx.conf`, `llms.txt`, `_dmarc`, Cursor Fix Prompt), Executive/Technical & White-Label PDFs, Markdown, and SARIF 2.1.0.

---

### Official Open-Source Repositories (MIT)

| Repository | Purpose | Quick Start |
| --- | --- | --- |
| **[`shipbastion/shipbastion-action`](https://github.com/shipbastion/shipbastion-action)** | 5-line GitHub Action PR Security, DMARC & AI-Search CI Gate | `uses: shipbastion/shipbastion-action@v1` |
| **[`shipbastion/shipbastion-mcp`](https://github.com/shipbastion/shipbastion-mcp)** | Official MCP Server for Cursor, Claude Desktop & Windsurf | `https://api.shipbastion.com/mcp` |

### 7 Free Zero-Signup Developer Utilities
- [100-App Pre-Launch Security Benchmark (2026)](https://shipbastion.com/benchmarks/100-indie-apps)
- [Supabase RLS & Anon Key Exposure Checker](https://shipbastion.com/tools/supabase-rls-checker)
- [Production `.js.map` SourceMap & JS Leak Checker](https://shipbastion.com/tools/sourcemap-checker)
- [DMARC RUA XML Report Analyzer](https://shipbastion.com/tools/dmarc-analyzer) · [SPF 10-Lookup Flattener](https://shipbastion.com/tools/spf-flattener)
- [HTTP Security Headers](https://shipbastion.com/tools/headers) · [AI Crawler & `llms.txt` Checker](https://shipbastion.com/tools/ai-crawler-check)

### 3-Part Video Walkthrough Series — [@ShipBastion on YouTube](https://www.youtube.com/playlist?list=PLCAqqx4mp45s)
1. [Cursor & Lovable Apps Leak API Keys — 4 Pre-Launch Fixes (4:12)](https://www.youtube.com/watch?v=_JVPpd24szI)
2. [Why SaaS Emails Land in Gmail Spam — 3-Min DMARC, SPF & DKIM Fix (3:20)](https://www.youtube.com/watch?v=6ALu1-PxCC8)
3. [Write llms.txt & Unblock ChatGPT / Perplexity Crawlers (2-Min Fix) (3:00)](https://www.youtube.com/watch?v=R2EB_D9RQXY)
