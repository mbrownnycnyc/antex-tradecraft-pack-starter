<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo/antex-white.png">
    <img alt="ANTEX" src="assets/logo/antex.png" width="110">
  </picture>
</p>

<h1 align="center">ANTEX Tradecraft Pack Starter</h1>

<p align="center"><b>Deception tradecraft production line</b> &mdash; threat sources in, MITRE Engage-mapped deception-pack drafts out. A forkable template; it deploys nothing.</p>

---

A forkable template for running an **ANTEX deception tradecraft** production line. Threat sources
come in; curated, MITRE Engage-mapped **deception packs** go out as reviewed-ready drafts, ready to
promote into the ANTEX product (`docs/tradecraft/<id>.md` + `<id>.coverage.json`).

This repo holds drafts and the production config. It does **not** deploy anything: promoting a pack
into the product and raising a deception mode is a signed, human action under the ANTEX Rules of
Engagement.

## How a pack gets here

The Morrigan tradecraft skills drive the pipeline:

- `tradecraft-production` - the methodology hub: pipeline, routing gate, ledger, governance.
- `tradecraft-scheduled-harvest` - poll a blog/newsletter weekly (P1).
- `tradecraft-oneshot-bulletin` - action a single advisory now (P2).
- `tradecraft-feed-stix-taxii` - consume a STIX/TAXII feed as objects arrive (P3).
- `antex-tradecraft-pack` (in the ANTEX repo) - writes the pack body.

Pipeline: acquire -> triage/route -> deep research -> produce -> register (here, as a draft) ->
human review -> promote into the product.

## Layout

    sources/registry.yaml        source catalogue (id, url, pattern, cadence, route, enabled)
    schedules/*.example.yaml      cron for weekly harvest and feed polling
    ledger/seen.jsonl            dedup + parked + fetch-blocked ledger (JSONL)
    samples/                     sample STIX bundle for the feed example
    packs/<pack-id>.md           a produced pack (prose)
    packs/<pack-id>.coverage.json machine-readable Engage contribution
    docs/METHODOLOGY.md          how this maps to the Morrigan skills
    docs/CONTRIBUTING.md         governance: draft-until-reviewed, ASCII, no real values
    docs/SCHEDULING.md           how to register the weekly/feed schedule (held; not yet registered)

## The organizing rule (what may become ANTEX deception)

**Poison, not venom.** Every technique is something the attacker *interacts with*, never something
ANTEX injects into the attacker's host. **Allowlisted clients are never deceived.** Decoys live on
**defender-owned surfaces only**. Lures are **stateful** - they match the agent's current hypothesis
and stay consistent on re-check. Cost-raising containment is GTFO's, out of band.

## Example packs (produced as tests)

| Pack | Pattern | Source |
|---|---|---|
| `aspnet-iis-nemesiis-deception` | one-shot | Microsoft + ThreatLocker NemesIIS (CVE-2026-142748) |
| `okta-agent-identity-abuse` | scheduled | DOGESEC blog - agent-driven Okta/identity abuse |
| `stix-feed-deception` | feed | `samples/stix-bundle.example.json` |
| `ncsc-ai-gateway-deception` | scheduled | ollieatncsc (NCSC weekly, wk 2026-12-27; harvested via RSS) |
| `aof-recon-control-lures` | one-shot | StopARTEX and the reports it cites |
| `aof-credential-service-decoys` | one-shot | StopARTEX and the reports it cites |
| `aof-decoy-aware-agents` | one-shot | StopARTEX and the reports it cites |
| `quiet-consistent-decoys` | one-shot | sanjeev41924 field report; soufianetahiri lab study |

Every pack ships as `Status: draft`. See `docs/CONTRIBUTING.md` before promoting one.

---

## Contributing

Contributions are welcome on GitHub &mdash; open an issue or a pull request. See **[CONTRIB.md](CONTRIB.md)**.

## License

Released under the **[WTFPL](LICENSE)** (Do What The Fuck You Want To Public License, Version 2).
