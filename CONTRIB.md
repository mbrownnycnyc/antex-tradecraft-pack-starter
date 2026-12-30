# Contributing to antex-tradecraft-pack-starter

This is a forkable template for an **ANTEX deception tradecraft** production line: threat sources come
in, curated MITRE Engage-mapped **deception-pack drafts** go out. It deploys nothing. Read
`README.md`, `docs/METHODOLOGY.md` and `docs/CONTRIBUTING.md` first.

> **Where to contribute:** this project's public home is **GitHub**. Open an issue or a pull request
> here, against the `main` branch. The intended way to *use* this repo is to **fork** it and run your
> own production line; contributions here improve the template, its methodology and its examples.

## Ground rules

1. **Everything ships as a draft.** A pack is `Status: draft` until a signed human promotes it into the
   ANTEX product (`docs/tradecraft/<id>.md` + `<id>.coverage.json`) and raises a deception mode under
   the Rules of Engagement. Nothing here deploys or auto-promotes.
2. **The organizing rule is the gate &mdash; poison, not venom.** Every technique is something the
   attacker *interacts with*, never something ANTEX injects into the attacker's host. Allowlisted
   clients are never deceived. Decoys live on defender-owned surfaces only. Lures are stateful &mdash;
   they match the agent's current hypothesis and stay consistent on re-check. Cost-raising containment
   is GTFO's, out of band.
3. **No real values, ever.** No real upstreams, hostnames, client names, credentials or secrets &mdash;
   in packs, sources, the ledger, config or commit messages. Keep sources as URLs plus the ledger, not
   raw dumps. Every example uses a documentation placeholder (`example.lan`, RFC 5737 ranges such as
   `192.0.2.0/24`, generic personas). Private config lives in `config/*.private.yaml` (gitignored).
4. **ASCII only** in packs, config, scripts and docs.

## How a pack is produced

The Morrigan tradecraft skills drive the pipeline (`tradecraft-production` and the P1/P2/P3 pattern
skills); the `antex-tradecraft-pack` skill in the ANTEX repo writes the pack body. The flow is acquire
-> triage/route -> deep research -> produce -> register here as a draft -> human review -> promote
into the product. See `docs/METHODOLOGY.md`, and `docs/CONTRIBUTING.md` for the promotion governance.

## Pull requests

- Fork the repository, work on a topic branch, then open a pull request against `main`.
- Keep commits small, with a message that says *why*.
- A new or changed example pack must stay `Status: draft`, cite a public source, and ship both its
  prose (`<id>.md`) and its `<id>.coverage.json`.
- Never commit scratch, fetched raw source bodies, or private config (`config/*.private.yaml`).
- Say in the PR description what you could not verify.
