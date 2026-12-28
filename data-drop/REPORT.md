# Email authentication posture of 50 popular websites

*Passive public-DNS scan of 50 well-known domains — 2026-12-28*

**Method:** every domain was checked with our [Email Auth Auditor](https://apify.com/molotow11/email-auth-auditor) engine: public DNS records (SPF, DMARC, DKIM selectors, MTA-STS TXT, BIMI), the public MTA-STS policy file, and MX records. No login, no active scanning, no email sent. Findings reflect public configuration at scan time; scores are our 0–100 heuristic.

## Headline numbers

- **47 of 50 domains (94.0%) enforce DMARC** (p=quarantine or p=reject). All 50 publish a record; 3 still only monitor (p=none).
- **SPF is universal in this set:** all 50 publish a record — 25 end with `-all`, 22 with `~all` (softfail), 3 omit an "all" mechanism.
- **41 (82.0%) have DKIM keys on common selectors**; custom selectors may exist but are not detected.
- **6 (12.0%) publish an MTA-STS record**; 3 (6.0%) have an enforceable policy.
- **26 (52.0%) publish a BIMI record**.
- No domain in this set uses a null MX.

## Grades

| Grade | Domains | Share |
|---|---|---|
| A | 48 | 96.0% |
| B | 2 | 4.0% |
| C | 0 | 0.0% |
| D | 0 | 0.0% |
| F | 0 | 0.0% |

## SPF

- Present: **50 / 50 (100.0%)**
- Ending policy: `-all` 25, `~all` 22, `?all` 0, `+all` 0, no "all" 3
- Over 10 DNS lookups (permerror risk): **0**

## DMARC

- Found: **50 / 50 (100.0%)**
- Policy: reject **39**, quarantine **8**, none **3**, invalid/missing 0
- Of the 50 published records, **2 (4.0%) have no rua= reporting address**

## MTA-STS & BIMI

- MTA-STS TXT record present: **6 / 50 (12.0%)**
- MTA-STS policy mode: enforce **3**, testing **2**, none **0**, no policy/record **45**
- BIMI published: **26 / 50 (52.0%)**

## MX providers

| Provider | Domains | Share |
|---|---|---|
| Google Workspace | 24 | 48.0% |
| Other / custom | 19 | 38.0% |
| Microsoft 365 | 6 | 12.0% |
| Cloudflare Email Routing | 1 | 2.0% |

## Most common findings

| Finding | Domains | Share |
|---|---|---|
| No MTA-STS policy | 44 | 88.0% |
| SPF ~all (softfail) | 22 | 44.0% |
| DKIM not found on common selectors | 9 | 18.0% |
| DMARC p=quarantine (not reject) | 8 | 16.0% |
| SPF missing "all" mechanism | 3 | 6.0% |
| DMARC p=none (monitoring only) | 3 | 6.0% |
| MTA-STS in testing mode | 2 | 4.0% |
| DMARC without rua= reporting | 2 | 4.0% |
| mta_sts_policy_unreachable | 1 | 2.0% |

## Takeaways

1. **DMARC is table stakes at the top:** 50/50 publish DMARC; 47 enforce (39 reject, 8 quarantine), 3 monitor only.
2. **SPF is near-universal, enforcement is softer:** 50 publish SPF, but 22 stop at ~all and 3 omit an "all" mechanism.
3. **MTA-STS is the real gap:** only 6 publish a record and 3 enforce it.
4. **BIMI is more common than expected:** 26 domains publish a BIMI record.

## Check your own domains

- Apify Actor: https://apify.com/molotow11/email-auth-auditor
- RapidAPI: https://rapidapi.com/molotow11/api/email-auth-auditor1
- MCPize MCP tool (also on Apify/MCPize): `email_auth_audit` in https://mcpize.com/mcp/domain-recon-mcp
- Zyla: Email Auth Deliverability Auditor API (ID 17724)

*Raw scan data: `results.json`.*