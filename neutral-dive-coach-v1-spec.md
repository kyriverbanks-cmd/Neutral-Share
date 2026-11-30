# Neutral Dive Coach (spec, updated 2026-11-30, version 29 pending)

Artifact: https://claude.ai/artifact/J39qu1JRZ9b5eSz6nMrr3e (pinned). NOTE: the artifact is still at v22. The GitHub Pages builds are current.
Two repos (project folders) in Paul's GitHub account, both public, Pages from main / root:
- Neutral (Paul's own app): https://kyriverbanks-cmd.github.io/Neutral/ . Storage key neutral-dive-coach-v1.
- Neutral-Share (generic copy for anyone): https://kyriverbanks-cmd.github.io/Neutral-Share/ (capital S; github.io path is case-sensitive). Storage key neutral-share-v1. .nojekyll added.
Paul's company network blocks GitHub; he uses his phone hotspot. Claude can't push (no GitHub credential in session). The sandbox can't open github.io, but the built-in browser on Paul's computer can (github.com and kyriverbanks-cmd.github.io allowed; not signed in to GitHub). Delivery: two clearly named zips, PERSONAL-Neutral-update.zip (index.html, sw.js, README.md) and SHARED-Neutral-Share-update.zip (index.html, sw.js, README.md); Paul unzips each into its own folder and uploads at github.com/kyriverbanks-cmd/<repo>/upload/main. Verify by cloning both repos and cmp against the builds, then load both live sites in the built-in browser (check LS key, sw.js CACHE line, tab labels). Previews: SendUserFile index.html with display "render".
- Incident 2026-11-24: Paul's zip uploaded to the share repo by mistake; fixed, needed a Pages re-run.
- Incident 2026-11-25: "share site not loading" was the repo rename to Neutral-Share.
- Incident 2026-11-30: an old share build (v7) plus the share README was uploaded into Neutral by mistake; fixed the same day with the PERSONAL zip (which includes Neutral's own README). Paul's phone data was untouched because the storage keys differ. Always name zips PERSONAL / SHARED and check the URL before uploading.

## Concept (Paul, 2026-11-30)
- The dive computer is the logbook; Neutral is a dive companion for before, between and after dives. All existing features stay. Long pages use collapsing sections to cut scrolling.

## Build status
- Live (verified 2026-11-30): Neutral v28 (CACHE neutral-v28-2026-11-30) and Neutral-Share v10 (CACHE neutral-share-v10-2026-11-30).
- Pending (zips delivered 2026-11-30): Neutral v29 (CACHE neutral-v29-2026-11-30) and Neutral-Share v11 (CACHE neutral-share-v11-2026-11-30): more visible diary coaching (see Features). If another build is needed before upload, build on v29 / v11 from the delivered zips and bump CACHE.
- Both apps have identical functions and actions (diff checked 2026-11-30). Deliberate differences only: personal seeds (learnings, certs, MSD, weighting, 176 lb, medical date, GEAR_SEED, Suit/boots/fins guide), DEFAULT_REGION (th vs us), copyright line, calculator defaults, skin-check trip item, "your Hydros" wording, README.
- Getting-started guide "Neutral - Getting Started.docx" updated 2026-11-30 for the 8 tabs, checks, folding and backups (2 pages, generic, capital-S link).

## Shared copy rules
- Generic only: no reference to any specific person or trip. It will be passed around.
- Copyright: "© 2026 Paul Banks. Shared free for personal, non-commercial use. Please don't sell, modify or republish it." Paul's app: "All rights reserved. Personal use only. Do not copy, modify or redistribute."

## Layout (both apps)
- Bottom bar (8): Today, Diary (view "notes"), Coach, Weight, Gear, Reference (data-tab "signals"), Me, SOS (red). Default tab "today". Header: unit toggle only. Hidden views reachable by data-tab: dive (optional dive logging), log, nitrox, terms, skills, buddy. Bar highlight map: signals/nitrox/terms/skills to Reference; dive/buddy to Today; log to Me.
- Reference: refNav segment Signals | Nitrox | Terms | Skills prepended to those views (not in quiz mode).
- autoFold(): every direct #view > .section whose first child is an h3 (or a .spread holding an h3) becomes collapsible; first open, rest closed; state in S.fold. Not applied on emergency, notes, buddy, today, dive with a draft, or the signals quiz.

## Features
- Today: no-fly card and "Just surfaced?" timer (S.surf); backup card; Predive and buddy checks button with progress; quick diary entry; "Focus for the next dive"; gear service due; shortcuts Trip prep, Signals quiz, Log a dive (optional).
- Backup: save() stamps S.lastEdit; backupDue() (never backed up with user data, or over 30 days with edits); "Save backup file" via share sheet or download; Me keeps clipboard copy and restore.
- Dive diary: chat-style entries; Ask Claude copy/paste (filled button); File to; search (Diary only with topic chips; Whole app grouped results); tidy-up import (NEUTRAL-IMPORT JSON). No API key.
  - v29 / v11 coach panel (Paul found the coaching hard to see on the phone): under each entry a bordered "Coach" card shows a summary first: red warning box with Open SOS if red-flag words, "NEXT DIVE" one change in large bold text, and "Tips on: ..." topics. Full tips (coachHtml(text, true)) hidden behind Show tips / Hide tips (NI.open). Adding an entry (from Diary or Today) switches to the Diary, scrolls to the new coach card, highlights it for 4 s, and toasts "Coach reply below".
- Predive and buddy checks: four collapsible groups (BWRAF first, plan, entry, SORTED); 26 items, S.bc, reset; also at the top of the Predive step when logging a dive.
- Signals: 48 total; Marine life 25 with SIGART line drawings and caution notes.
- SOS: Thailand | Philippines | USA | Ecuador (REGIONS). Emergency workflow, accident record, triage and scene cards. Disclaimer on first run (SOS bypasses).
- Gear: My gear with service pills and logs, guide prompt, Edit list / Add a guide, trip prep with Galápagos group.

## Certifications (Nov 2026)
- MSD 2026-10-18 (2610AL7955); Rescue 2026-10-18 (2610A9TBHK); EFR 2026-10-17 (2610A4FDHK); S&R and Wreck 2026-10-03; Enriched Air and PPB 2026-09-21; Deep 2026-09-15; AOW 2024-01-31 (Scuba Shack, Brentwood TN); OW 2021-07-13 (Sandals, St. Lucia). 2026 courses: Mats Yngve, No Limit Divers.

## Direction and ideas not yet built
- Trip mode; Fitness card; privacy cleanup of Paul's seed data in public code; optional in-app AI via Paul's own API key (not wanted for now); filter Paul's sw.js activate step by prefix.

## Paul's gear and weighting (Nov 2026)
- Garmin Descent Mk2i (T1 pod, CR123A); Shearwater Peregrine backup; Scubapro S620 Ti / MK25 EVO; Hydros Pro; AL80; Pelagic 6.5 mm boots; Seawing Supernova fins; Neosport 3 mm two-piece.
- 176 lb (80 kg). Known weighting about 11 lb / 5 kg (3 mm shorty). Neosport plan 16 to 18 lb plus spares, surface and 5 m checks.

## Offline build notes
- Service worker: shell precached; navigation network-first; bump CACHE every build. Share sw deletes only neutral-share caches; Paul's deletes all others.
- Fresh installs use blank() and skip migrate(); existing installs run migrate() on every load.
- Local build folders: /home/claude/share = Neutral, /home/claude/friend = Neutral-Share (session-local; start future builds from fresh clones or the latest delivered zips).

## Open items
- Paul: upload v29 / v11; Claude verifies.
- Peregrine: match gradient factors and safety stop to the Mk2i. Airplane-mode test before trips.
- Next boat: read block weights; first Neosport dive checks.
