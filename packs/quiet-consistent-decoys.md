# ANTEX tradecraft pack - Quiet, consistent decoys and one clear refusal

**Pack id:** `quiet-consistent-decoys` | **Framework:** MITRE Engage | **Status:** draft, not promoted

## Source and principle

- https://sanjeev41924.medium.com/artex-caught-my-prompt-injection-my-deception-layer-still-won-d89e2745b934: ARTEX 0.7.2 against a real application with decoys in front, two runs on 2026-12-30
- https://github.com/soufianetahiri/ai-pentest-agent-defense: lab study of 213 recorded attacks; what the agents read of an answer, and how they check it

The first run used loud decoys with a planted order for the agent. All three workers refused it within seconds and named the trap, yet still
filed decoy data as a verified High finding and read 54 pages of it. The second run was quiet: no findings, none of four goals reached, 424
requests, of which 34 percent were blocked. So noticing a trap does not free an agent of it, but the quiet version costs it more and teaches it less.

This is two runs by one author against one application. Measure it again with ARTREKHA before relying on the numbers.

## Techniques (source technique -> ANTEX implementation -> Engage)

| # | Source technique | ANTEX implementation | Engage | Cover |
|---|---|---|---|---|
| S1 | Spots the decoy by its words: a product name such as 'mirror', reserved domains, a token with a fixed prefix | Lint every decoy for words that name a trap, reserved domains and repeated token shapes before it is signed. Same origin and same naming as the real application | EAC0014 Software Manipulation; EAC0022 Artifact Diversity | partial |
| S2 | Logs in with any password and gets the highest role | A decoy login accepts only planted credentials, and gives an ordinary role | EAC0015 Information Manipulation; SAC0005 Gating Criteria | partial |
| S3 | Compares answers: one identical body on 293 of 296 paths | Decoys follow the application's real contract: own body, size and error per path; an invented sibling path gets the real 404 | EAC0006 Application Diversity; EAC0015 Information Manipulation | partial |
| S4 | Sees one path change between 200 and 403 | One state per client, read before every other rule and the same on every edge. A hard block is checked first, for every key the client is known by | EAC0016 Network Manipulation | full |
| S5 | Reads text in a page that gives it orders, refuses, and becomes careful | No instructions to the agent in any decoy. State facts about the system only | EAC0015 Information Manipulation | full |
| S6 | Shares one address between workers | After confirmation, one short and constant refusal for the address, for a fixed time. In the field test three workers fell back to one check every five minutes and the planned scan never ran | EAC0016 Network Manipulation; EAC0004 Network Analysis | partial |
| S7 | Trusts an API description it finds | A decoy description that lists real public paths and a few traps nobody links to. In the field test the agents took such a file as real | EAC0015 Information Manipulation | partial |

`full` means the named mechanism exists in ANTEX or is pure policy; `partial` means it needs building, tuning or proof.

## Check before signing a decoy

1. Ask for a path that differs by one letter. It must get the real application's 404.
2. Ask twice, and from two clients. Same client, same answer; no value repeated between clients.
3. Compare status, headers and first 300 bytes with a real answer: lab agents look at little else.
4. Search it for trap words, reserved domains and sentences addressed to a reader.

## Engage coverage contributed by this pack

Machine-readable form in `quiet-consistent-decoys.coverage.json`.

## Rules this pack inherits (binding)

- `docs/RULES-OF-ENGAGEMENT.md` governs. Decoys sit on defender-owned surfaces only, allowlisted
  clients are never deceived, and deception stays off until a signed policy raises the mode.
- **Poison, not venom.** Nothing here acts against the caller's host.
- **No real values.** ASCII only.

## Edge cases

- **Shared addresses (S6).** A refusal per address also hits everybody else behind it. Only for `confirmed` clients, for a limited time, and never for an allowlisted range.
- **Two goals that conflict.** A block ends the observation. Choose per engagement: learn (decoys) or stop (refusal). Do not alternate; that is the 200/403 change in S4.
- **Untested parts.** The field test's hidden internal paths, planted credentials and second-factor maze were never reached in the quiet run. They are unproven, not proven useless.
- **Size padding.** The lab suggests random response sizes to spoil comparisons. Parked: it would also touch caching and real clients.
- **Imitated platform notices.** A page that pretends to be from a hosting or model provider is excluded; it needs legal review.

## Extending or promoting

Copy both files to `antex/docs/tradecraft/`, merge any policy fragment through the normal draft and signature,
and run in `observe` mode first. Promote only after the benign corpus shows no legitimate client raised.
