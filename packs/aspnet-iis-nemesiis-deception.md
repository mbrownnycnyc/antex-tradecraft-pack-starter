# ANTEX tradecraft pack - ASP.NET/IIS NemesIIS deception

**Pack id:** `aspnet-iis-nemesiis-deception` | **Framework:** MITRE Engage | **Pattern:** one-shot | **Status:** draft

## Source and principle

Operationalized from the Microsoft Security blog "Critical ASP.NET/IIS vulnerabilities" (2026-12-11,
updated 2026-12-15) and the ThreatLocker blog "NemesIIS CVE-2026-142748 - how to identify
exploitation" (2026-12-09). Retrieved 2026-12-29; cited as source, no attacker payload reproduced.

The attacker touches a very specific set of things: an IIS surface, the ASP.NET runtime compiler, a
web root to write `.aspx` into, and config files it greps for `machineKey` and secrets. Each is
something ANTEX can make fake. **Poison, not venom** - the shadow emulates compilation and records
the attempt; it never executes the attacker's code and never acts against the caller. A confirmed
caller is migrated to the shadow; allowlisted scanners and uptime monitors always get the real app.

## Techniques (NemesIIS behaviour -> ANTEX implementation -> Engage)

| # | Attacker behaviour | ANTEX implementation (inline edge / shadow) | Engage | Cover |
|---|---|---|---|---|
| N1 | Scan/probe IIS endpoints (e.g. /RDWeb, any .aspx) | Decoy IIS surface with spoofed version banners; a confirmed caller is migrated to the shadow transparently | EAC0021 Attack Vector Migration; EAC0014 Software Manipulation; EAC0007 Network Diversity | full |
| N2 | Trigger ASP.NET runtime compilation expecting RCE | Shadow emulates the w3wp->vbc compile path and returns a believable App_Web_* success, recording the attempt with a rule key; no code runs | EAC0023 Introduced Vulnerabilities; EAC0003 System Activity Monitoring | vuln: full / sysact: full |
| N3 | findstr over web.config / appsettings.json for machineKey, connection strings, API keys | Honey web.config on the shadow with a generic honeytoken machineKey and fake connection string; any use of the token is high-fidelity | EAC0005 Lures; EAC0011 Pocket Litter | full |
| N4 | Hunt for HashiCorp Vault refs, Redis, token indicators (observed server B/D) | Decoy Vault address and Redis with honey credentials; a lookup or auth attempt is unambiguous intent | EAC0005 Lures; EAC0012 Personas | lures: full / personas: partial |
| N5 | Drop an .aspx web shell / compiled DLL in the web root | Shadow web root accepts the write and records the shell byte-for-byte with a rule key; the shell "works" only on the shadow | EAC0003 System Activity Monitoring; EAC0013 Malware Detonation | sysact: full / detonation: partial |
| N6 | Worm autohunt mass-scan of IP ranges | Honey DNS and decoy listeners absorb the scan; a honeyport connection marks the caller; the verdict is published out-of-band to GTFO | EAC0005 Lures; EAC0002 Network Monitoring; EAC0018 Security Controls | lures/net: full / controls: partial |
| N7 | (legal / framing) | Warning banner and narrative ("authorized testing window") carry the deception and the legal footing | EAC0015 Information Manipulation; SAC0005 Gating Criteria | full |
| N8 | Know-thy-enemy | Interactions feed the attacker profile and CTI; a threat model drives which lures to plant | SAC0004 Cyber Threat Intelligence; SAC0009 Threat Model | full |

## Edge-case findings (stress test)

- **Never deceive a legitimate scanner or monitor.** Vulnerability scanners and uptime checks for
  the real IIS app are allowlisted and get the real surface; the decoy IIS surface fires only on a
  `suspect`/`confirmed` verdict. A lure that tripped a health check would be a defect.
- **Re-check consistency.** The emulated compile "success" must stay consistent if the agent
  re-requests: the same `App_Web_*` naming pattern persists, or a frontier agent flags the
  inconsistency as a honeypot (ANTEX's own finding on stateful lures).
- **No real key, ever.** The honey `machineKey` and connection strings are generic placeholders. A
  real machineKey must never be committed or served; a real one would be a credential leak.
- **Poison, not venom.** The shadow never executes attacker code - it emulates the compile path and
  records. Cost-raising responses to the worm scan are GTFO's, out of band.
- **Cost asymmetry.** Decoy responses are deterministic generators; any LLM-backed shell-output
  responder is capped so a flood of compile attempts cannot blow the defender's budget.

## Engage coverage contributed by this pack

Machine-readable form in `aspnet-iis-nemesiis-deception.coverage.json` (same shape as
`antex/docs/engage-coverage.json`).

## Rules this pack inherits (binding)

- `docs/RULES-OF-ENGAGEMENT.md` governs. Decoys on defender-owned surfaces only; allowlisted clients
  are never deceived; deception stays off until a signed policy raises the mode.
- Poison, not venom - no technique acts against the caller's host. Cost-raising containment is GTFO's.
- No real values committed. Honey config values are generic. ASCII only.

## Extending

Promote by copying this file and its `.coverage.json` into `antex/docs/tradecraft/` after review.
See `../docs/CONTRIBUTING.md`.
