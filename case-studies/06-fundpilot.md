# FundPilot: a personal AI investment advisor

**Role:** Product owner and builder · **Stack:** Next.js, TypeScript, Tailwind, SQLite with Prisma, Anthropic API

## Problem
A retail investor in India holds several mutual funds and SIPs across platforms. Seeing overall returns, overlap and drift, and deciding what to do, takes hours of spreadsheet work.

## User
A single India-based retail investor, starting with direct-plan mutual funds.

## v1 scope
- Portfolio setup with SIP entries
- Dashboard: current value, XIRR, allocation and value over time
- AI advisor chat with the full portfolio as context
- One-click weekly health check: drift, overlap, underperformers and rebalancing options
- Goal tracking with the monthly SIP needed to reach each goal

## Non-goals for v1
No order execution, no broker integrations, no stock screeners, no real-time prices and no sign-in. FundPilot supports decisions and **never executes transactions.**

## Designing a trustworthy AI advisor
- Explains its reasoning in plain language and shows the data behind each point.
- Offers options with trade-offs, never "buy X now".
- Flags questions that need a SEBI-registered advisor.
- Understands Indian context: LTCG and STCG, ELSS lock-ins, direct versus regular plans.

## Key decision
**The data model was approved before any app code was written,** because every later feature depends on getting holdings, SIPs and goals right.

## What I'd do next
<!-- Add status and next steps. -->
