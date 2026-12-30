# ANTEX tradecraft pack - NCSC Cyber Defence weekly (awaiting source)

**Pack id:** `ncsc-cyberdefense-weekly` | **Framework:** MITRE Engage | **Pattern:** scheduled (ollieatncsc) | **Status:** awaiting-source

## Why this is a stub

This pack demonstrates the scheduled-harvest pattern's **degraded path**. The source is
"CTO at NCSC - Cyber Defence Analysis", a weekly blue/purple newsletter by Ollie Whitehouse
(`@ollieatncsc` / `ctoatncsc.substack.com`). On 2026-12-29 the Substack profile listing returned a
client-side shell with no retrievable posts (a real, common harvest failure). The run recorded a
`fetch-blocked` ledger entry with the remedy rather than inventing content.

No post body was available, so there is no technique table yet. Producing a pack from an empty fetch
would violate the methodology (sources are data; nothing was retrieved to operationalize).

## Remedy (how the next run produces a real pack)

Harvest one of, in order:

1. The publication archive page: `https://ctoatncsc.substack.com/archive`.
2. The RSS feed: `https://ctoatncsc.substack.com/feed`.
3. An operator-supplied direct post URL.

Then run `antex-tradecraft-pack` on the retrieved issue. The newsletter's stated remit is defensive
technical summaries for blue and purple teams, so the likely route is ANTEX deception (what the
issue says attackers look for -> matching lures) with an ARTREKHA accountability pack where the
issue describes an emulatable behaviour.

## Intended shape (filled in on first successful harvest)

| # | Source technique | ANTEX implementation | Engage | Cover |
|---|---|---|---|---|
| (awaiting a harvestable issue) | | | | |

## Rules this pack will inherit (binding)

- `docs/RULES-OF-ENGAGEMENT.md`: poison not venom; defender-owned surfaces only; allowlisted clients
  never deceived; deception off until a signed policy raises the mode. No real values; ASCII only.

## Status

`awaiting-source`. Do not promote. Replace this file once a post is harvested; update the ledger
entry from `fetch-blocked` to `produced`.
