# Methodology

This repo is the ANTEX half of the tradecraft-pack production line defined by the Morrigan skills.
The methodology lives in those skills; this file is the local pointer so a fork is self-explaining.

## The pipeline

    acquire -> triage/route -> deep research -> produce -> register (here) -> human review -> promote

- **acquire / triage / route / register / govern** are owned by the Morrigan skills:
  - `tradecraft-production` (hub: pipeline, routing gate, ledger, governance)
  - `tradecraft-scheduled-harvest` (P1 poll), `tradecraft-oneshot-bulletin` (P2 one-shot),
    `tradecraft-feed-stix-taxii` (P3 feed)
- **deep research + produce** are owned by `antex-tradecraft-pack` in the ANTEX repo.
- **promote** is a human action into `antex/docs/tradecraft/`.

## Routing (what reaches this repo)

A source produces an ANTEX pack when the attacker *interacts with* something we can make fake
(poison, not venom) and the lure can be designed so it never fires on an allowlisted client. The
routing gate (in `tradecraft-production/references/routing.md`) sends destructive/evasion behaviour
here as lure-design input and detection signal, not as anything ANTEX executes against a caller.
STIX indicators become honey/decoy match material, never hack-back.

## Pack format

Exactly the ANTEX product format:

- `packs/<pack-id>.md` - source and principle, a technique table (source technique -> ANTEX
  implementation (inline edge / shadow) -> Engage id -> coverage), inherited rules, how to extend.
- `packs/<pack-id>.coverage.json` - the machine-readable Engage contribution, same shape as
  `antex/docs/engage-coverage.json`, with a `techniques` back-reference.

## Promotion

See `CONTRIBUTING.md`. In short: review against the ANTEX RoE, copy `<id>.md` and
`<id>.coverage.json` into `antex/docs/tradecraft/`, add the index row. Deception does not go live by
being written - a signed policy raises the mode.
