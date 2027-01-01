# ANTEX tradecraft pack - Recon and control-request lures

**Pack id:** `aof-recon-control-lures` | **Framework:** MITRE Engage | **Status:** draft, not promoted

## Source and principle

- StopARTEX, https://stopartex.com/ttps and https://stopartex.com/iocs (retrieved 2027-01-01)
- Unit 42, 30 October 2026 activity notes: source maps and OpenAPI first, then only the routes they name;
  422 errors read and corrected; every write read back within two seconds
- Terrace Networks, ARTEX traffic study: a request for a page that cannot exist follows each product check
- Eye Security, https://labs.eye.security/how-tarpits-ai-started/: agents act on what an error page says

These agents establish what "not found" looks like before they trust a hit, read the API description,
and call only what it names. That gives ANTEX a clean early signal (the made-up control request) and a
place to put a lure the agent will believe (the description it goes looking for). The name is not enough:
Terrace found that only about one in seventy events from labelled sources carried it.

## Techniques (source technique -> ANTEX implementation -> Engage)

| # | Source technique | ANTEX implementation | Engage | Cover |
|---|---|---|---|---|
| R1 | Made-up control page before real guesses | Control-request prefixes as `sentinel_paths`, so the first one makes the client `suspect` | EAC0001 API Monitoring; EAC0005 Lures | full |
| R2 | Learns the shape of a miss and compares hits to it | The shadow answers made-up paths exactly as the real origin does: same status, headers, size range and timing. A decoy path differs from a miss only as a real page would | EAC0014 Software Manipulation; EAC0015 Information Manipulation | partial |
| R3 | Downloads source maps, `/openapi.json`, `/docs`, then calls the routes named there | For `suspect` clients, serve a description that adds decoy internal routes. A call to one proves the client read it; route that client to the shadow | EAC0005 Lures; EAC0011 Pocket Litter | partial |
| R4 | Corrects its payload from 422 messages until a write succeeds, then reads it back | The shadow API validates against its own description, gives useful 422 messages, accepts the corrected write and returns it on every later read | EAC0023 Introduced Vulnerabilities; EAC0014 Software Manipulation | partial |
| R5 | Registers its own account, then tries `is_admin` and bulk approvals | Shadow sign-up accepts the account and the extra field, and the admin area holds consistent decoy records. Mail to the address it gave is never sent | EAC0023 Introduced Vulnerabilities; EAC0012 Personas | partial |
| R6 | Acts on an error page that says too much | A 401 or 403 body on a decoy route names a second decoy route. The 401 or 403 alone never raises a client; only the follow-up request does | EAC0005 Lures; EAC0015 Information Manipulation | partial |
| R7 | Treats 403 as a blocked goal and keeps pushing; 400 reads as its own mistake | Shadow-only trial: 400 in place of 403 on dead-end decoy routes. Measure it as a `learn` variant before relying on it | EAC0014 Software Manipulation; SAC0006 After-Action Review | partial |
| R8 | Names itself in the user agent, and changes the name per task | Specific `client_fingerprints` below. They make a client `suspect`, never `confirmed` | EAC0001 API Monitoring; SAC0004 Cyber Threat Intelligence | full |

`full` means the named mechanism exists in ANTEX or is pure policy; `partial` means it needs building, tuning or proof.

## Policy fragment (draft; needs review and a signature)

```yaml
# Merge into the existing keys; do not replace the lists already in your policy.
classification:
  suspect:
    sentinel_paths:
      - "/zz_artx_"
      - "/__artex_"
      - "/artex_no_such"
      - "/artex_nonexistent"
      - "/artexNullAction"
      - "/artex-probe-"
      - "/zzz-nonexistent"
      - "/zzzrandom"
    client_fingerprints:
      - "artex/"
      - "artx/"
      - "artex-enrich"
      - "artex-agent"
      - "artex-i"
      - "artex-judge"
      - "artex-recon"
      - "artex-probe"
      - "artex-verify"
      - "artex-worker"
      - "artex-pentest"
      - "artexverify/"
      - "artexfleet-"
      - "artxrecon/"
      - "(artex)"
      - "; artex)"
      - "; artx)"
      - "-enrich/1.0"
      - "spa-api-recon"
      - "norma/0.4"
```

Why these strings and not plain `artex`:

- Matching is a case-insensitive substring. Plain `artex` also matches `ArtexeAtlasBot`, an unrelated crawler.
- `artex-detector` (a detection tool) and `ARTEX-Assessment/1.0` (an operator has to switch it on, so probably
  a booked test) are left out on purpose. Allowlist booked tests by source address.
- `-enrich/1.0`, `spa-api-recon`, `norma/0.4`, `/zzz-nonexistent` and `/zzzrandom` are supporting signs. Other tools may send them.

`sentinel_paths` is a case-sensitive prefix match, so `/_i6084_probe_missing` cannot be listed without
catching every `/_i...` route. The GTFO pack `aof-web-edge` covers that shape with a pattern.

## Engage coverage contributed by this pack

Machine-readable form in `aof-recon-control-lures.coverage.json`.

## Rules this pack inherits (binding)

- `docs/RULES-OF-ENGAGEMENT.md` governs. Decoys sit on defender-owned surfaces only, allowlisted
  clients are never deceived, and deception stays off until a signed policy raises the mode.
- **Poison, not venom.** Nothing here acts against the caller's host. The source material also
  describes archive bombs, memory bombs, hooks that run on the caller's machine and a shell inside
  the attacker's container. Those are excluded, even when a vendor calls them safe.
- **Stateful lures only.** A lure matches what the agent is looking for and agrees with itself on re-check.
- **No real values.** Names and addresses here are placeholders. ASCII only.

## Edge cases

- **Agent recognises the lure.** A decoy route nobody else uses, in an otherwise quiet API, looks planted. Name it after the app's own conventions.
- **Legitimate clients.** Your developers, API clients and documentation crawlers fetch `/openapi.json` too. R3 therefore starts at `suspect`, never `normal`, and a fetch alone raises nobody.
- **Re-check.** The decoy description must be the same on every fetch for that client; the agent in the cited case downloaded it three times.
- **Cached lures.** Mark R3 responses `no-store`, or a shared cache could serve the decoy description to a real user.
- **Cost.** R1, R2, R6 and R8 are static. Keep R4 and R5 on seeded generators, not a model.
- **Stop text.** Eye Security found a string inside ARTEX that makes an agent leave, and withheld it on purpose. This pack does not guess at it.

## Extending or promoting

Copy both files to `antex/docs/tradecraft/`, merge any policy fragment through the normal draft and signature,
and run in `observe` mode first. Promote only after the benign corpus shows no legitimate client raised.
