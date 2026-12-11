# DojoScore: Taekwondo tournament management

**Role:** Product owner and builder · **Status:** clickable prototype, pilot planned

## Problem
Local Taekwondo tournaments still run on paper sheets and manual scoreboards. Scores are slow to publish, disputes are hard to settle and venues often have weak internet.

## Users
- **Referees and judges** scoring bouts in real time
- **Tournament desk** handling registration, draws and results
- **Athletes, coaches and spectators** watching the scoreboard

## What I built
A prototype with three connected interfaces:
- A large-format **scoreboard** for the venue
- A **mobile judge** app for scoring
- A **laptop admin desk** for registration and management

## Key decisions
1. **Offline-first on a local network.** The system runs on a LAN (Node.js, SQLite, Socket.io, PWA) so a tournament never stops because the venue Wi-Fi drops.
2. **Three purpose-built screens** instead of one app, because each user works in a different place under different pressure.
3. **A four-gate pilot rollout,** so each stage is proven at a real event before the next one starts.

## Success measures
<!-- Add targets, e.g. time from bout end to published result, number of score disputes, events run without paper backup. -->

## What I'd do next
<!-- Add pilot results and next steps once the pilot runs. -->
