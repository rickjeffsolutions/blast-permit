# CHANGELOG

All notable changes to BlastPermit are documented here.

---

## [2.4.1] - 2026-05-14

- Fixed a regression where seismograph report scheduling would silently drop jobs for jurisdictions that require 72-hour pre-blast notice instead of the standard 48 (#1337)
- Neighbor notification letter templates for New Mexico and Arizona were pulling the wrong county clerk address — patched the jurisdiction lookup to stop doing that
- Minor fixes

---

## [2.4.0] - 2026-04-03

- Added support for 4 new jurisdictions (finally got to Wyoming and two more Colorado counties that kept coming up in support requests) — BlastPermit now covers 47 jurisdictions (#1201)
- Overhauled the post-blast compliance archiving flow; records now get tagged with the originating permit ID consistently instead of only when the inspector upload happened to come through in the right order (#1189)
- The form pre-fill logic for MSHA Part 77 submissions had been silently truncating site descriptions over 240 characters; that's fixed, and I added a warning in the UI so you know when you're close to the limit (#1198)

---

## [2.3.2] - 2026-01-22

- Performance improvements
- Addressed an edge case where the regulatory body filing queue would stall if two permits for adjacent parcels were submitted within the same 30-second window (#892) — this was painful to track down
- Updated PDF generation for neighbor notification packets to include the new mandatory disclosure language that a handful of western states started requiring last quarter

---

## [2.2.0] - 2025-08-09

- Big one: real-time jurisdiction rules now check for county-level ordinance overrides before surfacing required forms, so you stop getting told you only need the state forms when your county has added three more (#441)
- Permit expiration tracking actually sends reminder emails now — the logic was wired up but the job wasn't running, which is embarrassing
- Reworked the operations dashboard to surface active permits by blast window instead of by filing date; feedback was pretty consistent that the old view wasn't how anyone actually thinks about their schedule
- Minor fixes