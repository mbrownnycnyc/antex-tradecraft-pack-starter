# Registering the weekly schedule (not yet registered)

Status (2026-12-29): **held.** The schedule templates in `schedules/` are written but **not
registered** anywhere - no live weekly run exists yet. This is deliberate; register when ready using
one of the two paths below.

Prerequisite for the cloud path: the Morrigan skills repo and this starter repo must be pushed to a
git remote first - a cloud agent clones from a URL and cannot see local files.

## Path A - local cron (no push needed, runs on this workstation)

Runs Claude Code headless against the local repos and skills weekly. Example crontab entry
(Mondays 14:00 local, offset from the ARTREKHA run), adjust the path and flags to your setup:

    # m h dom mon dow  command
    0 14 * * 1  cd /home/matt/Work/antex-tradecraft-pack-starter && \
      claude -p "Run the tradecraft-scheduled-harvest skill for the enabled scheduled sources in \
      sources/registry.yaml whose route includes antex; register any new drafts (<id>.md + \
      <id>.coverage.json) under packs/ and update ledger/seen.jsonl; report what was produced, \
      parked or fetch-blocked. Do not promote drafts into the product." >> ledger/cron.log 2>&1

Or a systemd user timer (`~/.config/systemd/user/antex-harvest.{service,timer}`) with
`OnCalendar=Mon 14:00`. Nothing leaves the machine; remove the entry to stop.

## Path B - cloud scheduled task (needs the repos pushed first)

1. Push `morrigan` and this repo to a git remote the cloud environment can clone.
2. Use the Morrigan `schedule` skill to create a weekly task from
   `schedules/weekly-harvest.example.yaml` (name `antex-tradecraft-weekly-harvest`, cron Mondays
   14:00). Point `sources` at the pushed repo URL(s); set the prompt to the one in the template.
3. The cloud agent has no local context, so the prompt must be self-contained (the template's is).

## Note on the ollieatncsc source

Its Substack profile listing is client-side and blocks automated fetch; the scheduled run must
harvest the RSS feed (`https://ctoatncsc.substack.com/feed`) or the `/archive` page, not the profile
URL. The 2026-12-27 issue was harvested this way to produce `packs/ncsc-ai-gateway-deception`.

## Feed (P3) polling

`schedules/taxii-feed.example.yaml` follows the same two paths; replace the example TAXII collection
with a real one and keep the `added_after` cursor beside the ledger.
