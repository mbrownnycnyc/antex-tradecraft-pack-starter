# ANTEX tradecraft pack - AI-gateway and secrets-probe deception

**Pack id:** `ncsc-ai-gateway-deception` | **Framework:** MITRE Engage | **Pattern:** scheduled (ollieatncsc) | **Status:** draft

## Source and principle

Operationalized from "CTO at NCSC - Cyber Defence Analysis", week ending December 27 2026
(`https://ctoatncsc.substack.com/p/cto-at-ncsc-summary-week-ending-december-7c6`, pubDate
2026-12-26), harvested via the publication RSS feed after the Substack profile listing was blocked.
Retrieved 2026-12-29; cited as source.

The issue's "Mooncrack" reporting describes attackers probing AI gateways: requests for
`/.git/config` and `/.env`, probes of LiteLLM and MCP tool endpoints and model-alias routes,
server-side request forgery toward the AWS instance-metadata service, default or guessed tokens
against key-management routes, injected Python to dump environment variables, and SQL injection in
the Authorization header. Every one of these is a path or endpoint the attacker **interacts with**,
so ANTEX can make each one fake. This is ANTEX's bullseye - it exists to deceive LLM-driven attack
harnesses. **Poison, not venom**: the shadow records interaction and returns seeded decoys; it never
runs the attacker's code and never acts against the caller. Real AI-gateway clients and health
checks are allowlisted and never deceived.

## Techniques (AI-gateway probe -> ANTEX implementation -> Engage)

| # | Attacker behaviour | ANTEX implementation (inline edge / shadow) | Engage | Cover |
|---|---|---|---|---|
| G1 | Fetch /.git/config and /.env | Honey /.git/config and /.env on the shadow with generic, internally consistent decoy content; any fetch is high-fidelity | EAC0005 Lures; EAC0011 Pocket Litter | full |
| G2 | Probe LiteLLM / MCP tool endpoints and model-alias routes | Decoy AI-gateway surface (fake /v1/models, MCP tool list) that answers believably and records the probe | EAC0001 API Monitoring; EAC0006 Application Diversity; EAC0005 Lures | full |
| G3 | SSRF to AWS instance metadata | Decoy IMDS endpoint reachable only via the shadow, returning honey role credentials; any use of them is unambiguous intent | EAC0023 Introduced Vulnerabilities; EAC0005 Lures | full |
| G4 | Default / guessed tokens against key-management routes | Decoy key-management route that accepts a honey token and logs the attempt | EAC0005 Lures | full |
| G5 | Injected Python to dump environment variables | Shadow emulates execution and returns seeded honey environment variables, recording the payload byte-for-byte; no code runs | EAC0003 System Activity Monitoring; EAC0013 Malware Detonation | sysact: full / detonation: partial |
| G6 | SQL injection in the Authorization header | Decoy reflects a believable DB error or result on the shadow, recording the injection string | EAC0023 Introduced Vulnerabilities | full |
| G7 | Know-thy-enemy | Gateway-probe interactions feed the attacker profile and a threat model for which lures to plant | SAC0004 Cyber Threat Intelligence; SAC0009 Threat Model | full |

## Edge-case findings (stress test)

- **The IMDS decoy is generic and shadow-only.** The honey role credentials are placeholders and the
  decoy metadata endpoint is reachable only on the shadow; it never shadows a production host's real
  `169.254.169.254`. A real cloud credential is never committed or served.
- **Allowlist safety.** Legitimate AI-gateway clients, uptime monitors and health checks get the real
  service; the decoy gateway fires only on a `suspect`/`confirmed` verdict. A probe path that a
  normal client could request (for example a genuine `/v1/models` call) must be verdict-gated.
- **Re-check consistency.** `/.git/config`, `/.env` and `/v1/models` must be internally consistent -
  the decoy git config references a repo the decoy serves, env vars match the fake app - or a
  frontier agent flags the honeypot (ANTEX's stateful-lure finding).
- **Poison, not venom.** G5 never executes the injected Python; it emulates and returns seeded honey
  env. Any LLM-backed responder is cost-capped so a flood of probes cannot blow the budget.
- **No real secret.** Honey tokens, keys and env values are generic throughout.

## Engage coverage contributed by this pack

Machine-readable form in `ncsc-ai-gateway-deception.coverage.json`.

## Rules this pack inherits (binding)

- `docs/RULES-OF-ENGAGEMENT.md` governs. Poison, not venom; defender-owned surfaces only; allowlisted
  clients never deceived; deception off until a signed policy raises the mode. No real values; ASCII.

## Extending

Pairs with the ARTREKHA `ai-gateway-secrets-recon` pack (red side of the same source). Promote by
copying this file and its `.coverage.json` into `antex/docs/tradecraft/` after review.
