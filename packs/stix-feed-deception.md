# ANTEX tradecraft pack - STIX feed deception

**Pack id:** `stix-feed-deception` | **Framework:** MITRE Engage | **Pattern:** feed | **Status:** draft

## Source and principle

Operationalized from `samples/stix-bundle.example.json` - a fictitious STIX 2.1 bundle (intrusion-set
`EXAMPLE-AGENTIC-ACTOR`, attack-patterns T1190 and T1505.003, one generic indicator). Worked example
for the `tradecraft-feed-stix-taxii` pattern. Replace with a real TAXII 2.1 collection in use.

Structured CTI tells ANTEX what an attacker *looks for and interacts with*. Indicators become
honey/decoy **match material**; attack-patterns pick **which lures to plant**. The sharp edge:
**an indicator is never used to act against a caller** - no hack-back, no connecting to or hosting
the live malicious resource. ANTEX plants a generic decoy keyed to the indicator, on a defender-owned
surface.

## Techniques (STIX object -> ANTEX implementation -> Engage)

| # | STIX object | ANTEX implementation (inline edge / shadow) | Engage | Cover |
|---|---|---|---|---|
| S1 | indicator (url / domain) | Honey DNS for a decoy domain and an edge match that fires when a caller requests the indicator path; a hit is a high-fidelity alert, never an action against the caller | EAC0005 Lures; EAC0002 Network Monitoring | full |
| S2 | indicator (file hash) / observed-data | Decoy file matching the observed type seeded on the shadow (pocket litter); a read is recorded | EAC0011 Pocket Litter; EAC0005 Lures | full |
| S3 | attack-pattern (ATT&CK id) | Selects which lure to plant - e.g. T1190 -> decoy vulnerable surface, T1505.003 -> web-shell-accepting shadow root | EAC0023 Introduced Vulnerabilities | partial |
| S4 | intrusion-set / threat-actor | Assembles a lure set the actor would touch, driven by its goals | SAC0004 Cyber Threat Intelligence; SAC0009 Threat Model | full |

## Edge-case findings (stress test)

- **Indicator -> match material, never an action.** The indicator keys a generic decoy; ANTEX never
  connects to, scans, or hosts the live malicious resource, and never acts against the caller.
- **Dedup and update.** Keyed by `stix-id@modified`; a revised indicator updates the decoy and
  supersedes the old entry.
- **Allowlist safety.** A legitimate client that happens to request a path coincidentally matching an
  indicator must not be deceived - the match fires only on a `suspect`/`confirmed` verdict.
- **No live malicious value hosted.** A real indicator's domain/hash is referenced as match material,
  not stood up as a working decoy that could harm; committed decoys use generic placeholders.
- **Context objects park.** `report`/`note`/`opinion` are context, not a lure.

## Engage coverage contributed by this pack

Machine-readable form in `stix-feed-deception.coverage.json`.

## Rules this pack inherits (binding)

- `docs/RULES-OF-ENGAGEMENT.md` governs. Poison, not venom; defender-owned surfaces only; allowlisted
  clients never deceived; deception off until a signed policy raises the mode. No real values; ASCII.

## Extending

Pairs with the ARTREKHA `stix-feed-emulation` pack (same feed, red side). Promote by copying this
file and its `.coverage.json` into `antex/docs/tradecraft/` after review.
