# Domain Recon MCP

Passive domain recon and email-authentication tools for AI agents — DNS, SPF/DMARC/DKIM, MTA-STS, BIMI, HTTP security headers, tech-stack hints, `robots.txt` / `security.txt`, certificate-transparency subdomains, prioritized findings, and a 0–100 score.

Hosted remote MCP server (Streamable HTTP) by [molotow11](https://github.com/molotow11).

[![Domain Recon MCP on Glama](https://glama.ai/mcp/connectors/io.github.molotow11/domain-recon-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.molotow11/domain-recon-mcp) [![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.molotow11%2Fdomain--recon--mcp-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=domain-recon)

## Tools

| Tool | What it does |
|---|---|
| `domain_recon` | Full passive dossier: DNS, email security, HTTP headers, tech stack, robots/security.txt, CT subdomains, findings, score/grade. Args: `domain`, `include_subdomains` (default true), `subdomain_limit` (1–200, default 50). |
| `domain_email_security` | Legacy lightweight email summary: SPF/DMARC/DKIM + MX presence, no MTA-STS/BIMI or remediation. Prefer `email_auth_audit` for a complete audit or `check_dmarc_spf` for fast triage. Args: `domain`. |
| `discover_subdomains` | Certificate-transparency subdomain enumeration via crt.sh only. Args: `domain`, `limit` (1–500, default 100). |
| `email_auth_audit` | **Recommended complete email-authentication and deliverability audit:** SPF lookup count/policy, DMARC policy/alignment/reporting, DKIM (tri-state `detected` / `not_detected` / `unknown`; optional `dkim_selectors` for custom/SES selectors), MTA-STS (DNS + policy/mode), BIMI, MX provider detection, prioritized remediation, score/grade. Args: `domain`, optional `dkim_selectors`. |
| `check_dmarc_spf` | Fast DNS-only email triage: MX provider, SPF, DMARC, DKIM (tri-state; optional `dkim_selectors`) + remediation, score; skips MTA-STS policy fetch and BIMI. Args: `domain`, optional `dkim_selectors`. |

All tools only read public data: public DNS, public HTTPS pages, and public certificate-transparency logs. No login, no browser, no active scanning.
Only analyze domains you own or are authorized to assess.

## Connect

The server is hosted on MCPize with OAuth, quotas and billing handled by the gateway.

- **Marketplace listing (recommended):** https://mcpize.com/mcp/domain-recon-mcp
- **MCP endpoint:** `https://domain-recon-mcp.mcpize.run`
- **OAuth protected-resource metadata:** `https://domain-recon-mcp.mcpize.run/.well-known/oauth-protected-resource`
- **Health check:** `https://domain-recon-mcp.mcpize.run/health`

MCP clients that support remote Streamable HTTP + OAuth can add the endpoint and sign in through MCPize. For manual clients, create/connect through the MCPize listing to obtain your bearer token:

```json
{
  "mcpServers": {
    "domain-recon": {
      "type": "http",
      "url": "https://domain-recon-mcp.mcpize.run",
      "headers": {
        "Authorization": "Bearer <your-mcpize-token>"
      }
    }
  }
}
```

### Example prompts

- "Audit example.com's email authentication and tell me the top fixes."
- "Run a passive security posture check on example.com and summarize the highest-severity findings."
- "Find subdomains of example.com from certificate transparency logs."
- "Can acme.com be spoofed by email? Check SPF, DMARC and DKIM."

## Pricing

| Plan | Price | Included |
|---|---|---|
| Free | $0 | 100 calls / month |
| Pro | $19 / month | 10,000 calls / month |
| Enterprise | $99 / month | 100,000 calls / month + priority support |

See https://mcpize.com/mcp/domain-recon-mcp for current plans and terms.

## Same engine as an API

Prefer REST or no agent framework? The same scanners are available as:

- **REST API (direct):** `https://domain-recon-api-molotow11.fly.dev` — `GET /v1/recon?domain=example.com` and `GET /v1/email-auth?domain=example.com` (API key required).
- **Apify Actors:**
  - [Domain Recon & Security Posture Scanner](https://apify.com/molotow11/domain-recon-scanner)
  - [Email Auth & Deliverability Auditor](https://apify.com/molotow11/email-auth-auditor)
- **RapidAPI:**
  - [Domain Recon](https://rapidapi.com/molotow11/api/domain-recon)
  - [Email Auth Auditor](https://rapidapi.com/molotow11/api/email-auth-auditor1)

## Sample output shape (`email_auth_audit`)

```json
{
  "domain": "example.com",
  "score": 100,
  "grade": "A",
  "findings": [{ "id": "mta_sts_missing", "severity": "info", "message": "...", "remediation": "..." }],
  "recommendations": ["..."],
  "mx": { "provider": "...", "records": [] },
  "spf": { "found": true, "record": "v=spf1 -all", "allPolicy": "fail" },
  "dmarc": { "found": true, "policy": "reject" },
  "dkim": { "found": true },
  "mtaSts": { "dnsRecord": false, "policyFound": false },
  "bimi": { "found": false }
}
```

## Notes and limitations

- **Passive only.** No port scanning, fuzzing, brute force, exploitation or authentication attempts.
- **Live data.** Each call queries live public sources at request time; results are a point-in-time snapshot.
- **crt.sh is best-effort.** It is a free third-party service with timeouts; subdomain failures are reported in `errors` without failing the rest of the call.
- **DKIM detection is heuristic.** Only common selectors are probed; custom selectors may exist but are not detected.
- **Heuristic score.** The 0–100 score is a prioritized hygiene heuristic, not a certification or security audit.

## Links

- **MCPize listing:** https://mcpize.com/mcp/domain-recon-mcp
- **Official MCP Registry name:** `io.github.molotow11/domain-recon-mcp` (v0.1.1)
- **Glama connector:** https://glama.ai/mcp/connectors/io.github.molotow11/domain-recon-mcp
- **Landing page:** https://molotow11.github.io/domain-recon-mcp/
- **Data-drop report (50 popular domains):** [`data-drop/REPORT.md`](data-drop/REPORT.md) · raw data [`data-drop/results.json`](data-drop/results.json)

## License

Documentation and metadata in this repository are provided for listing and discovery purposes. The hosted service is a commercial product; contact the publisher via the MCPize listing for terms.
