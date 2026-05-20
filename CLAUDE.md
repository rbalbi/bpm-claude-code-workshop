# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Overview

This is a **product management workspace** for SterileFlow — a fictitious B2B SaaS company used as a workshop environment. There is no application code here; all work produces markdown documents (PRDs, briefs, research synthesis, etc.).

## Company

**SterileFlow** connects mid-size hospitals (50–400 beds) to certified garment cleaning partners via a mobile and web app — on-demand pickup and 24-hour return of scrubs, gowns, and linens. Series A ($12M, a16z), ~40 employees, operating in Austin TX, Houston TX, and Denver CO.

- **SaaS subscription:** $500–$2,000/month per hospital (tiered by bed count)
- **Per-pickup fee:** $45–$120 per pickup
- **Key metrics:** 47 hospital clients, 22h avg turnaround, 94% on-time pickup rate, NPS 61, ~1,400 pickups/month

Full company context: `/company/company-overview.md`

## Key Personas

- **Diana Reyes** — Hospital Director, 180-bed regional hospital, Austin TX. Cares about compliance, cost predictability, and board-ready reporting.
- **Marcus Webb** — Facilities Manager, 220-bed hospital, Houston TX. Power user; wants integrations, webhooks, and real-time data. Currently runs a shadow spreadsheet system.
- **Sandra Cho** — Head of Nursing, 150-bed hospital, Denver CO. Low tech engagement; delegates app use to her admin. Cares only that scrubs are there at shift start.

Full persona profiles: `/research/personas.md`

## Workspace Structure

```
/company/
  company-overview.md       — business model, metrics, team, current challenges
  prd-template.md           — required template for all PRDs
  competitive-landscape.md  — profiles of Medline, Cintas, SpinCycle Health, and in-house laundry

/research/
  personas.md               — full profiles for Diana, Marcus, and Sandra
  interviews/               — 5 transcripts (Diana Reyes, Marcus Webb, Sandra Cho, Robert Kim, Patricia Osei)

/briefs/
  live-tracking-brief.md    — approved for discovery; real-time garment tracking feature
  prd-internationalization.md — draft PRD for Spanish-language support and Mexico City expansion
```

## PRD Instructions

Always use `/company/prd-template.md` as the base for new PRDs. Every PRD must include:
- OKR-formatted success metrics (one Objective + 2–4 Key Results, each time-bound)
- At least three user stories in the required format
- At least one grounding quote or data point from `/research/interviews/`

## Style Rules

- User stories: **As a [persona], I want [action] so that [outcome].**
- Lead with the user problem, not the solution.
- Plain, direct language — no marketing language in internal docs.
- Competitive comparisons must reference `/company/competitive-landscape.md`.

## Current Product Priorities

1. **Live Garment Tracking** (`/briefs/live-tracking-brief.md`) — highest-priority feature; approved for discovery. Addresses the #1 NPS complaint and 2 recent churns totaling ~$38K ARR.
2. **Internationalization / Spanish locale** (`/briefs/prd-internationalization.md`) — draft PRD; unlocks Mexico City pipeline and reduces friction for Spanish-speaking staff at US accounts.
