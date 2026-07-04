---
name: easeclaw
description: Work an EaseClaw lead pipeline — pull warm leads scored by buying intent, read the source posts, generate reply drafts in the owner's voice, and update pipeline status. Use when the user asks about their leads, wants replies drafted, or wants their pipeline worked. Requires EASECLAW_API_KEY.
---

# EaseClaw — your lead-finding agent's toolkit

EaseClaw monitors Reddit, Hacker News, Stack Overflow, GitHub, X, Quora, Product Hunt,
the open web, LinkedIn, Medium and Indie Hackers for people describing the problem the
user's business solves, scores each post 0–100 by buying intent, and drafts replies in
the user's voice.

## Rule 1 — you never send anything

There is no send. There is no post. EaseClaw has no tool or endpoint that publishes a
reply, and neither do you on its behalf. You find, read, draft, and track. **The human
reviews and sends every reply themselves.** If the user asks you to post a reply for
them, decline and hand them the draft + the permalink instead.

## Rule 2 — drafting costs money

`draft_reply` / `POST /draft` uses the account's daily AI budget (hard-capped per plan).
Don't loop drafts speculatively; draft the leads the user actually wants to answer.
On `budget_reached` (429), stop drafting — the budget resets at midnight UTC.

## Setup

- MCP (preferred): `claude mcp add --transport http easeclaw https://www.easeclaw.com/api/mcp --header "Authorization: Bearer $EASECLAW_API_KEY"`
- REST: same key against `https://www.easeclaw.com/api/v1/*` — full schema at https://www.easeclaw.com/openapi.json
- Keys are minted at https://www.easeclaw.com/leads/api (shown once; revocable).

## Core workflow

1. **See what's warm:** `list_leads` (or `GET /api/v1/leads?min_score=70&limit=10`).
   Leads are scored 40–100, best first. Bodies are truncated in lists.
2. **Read before you draft:** `get_lead` for the full source post + the AI's scoring
   reason. Judge fit yourself — an honest "skip this one" beats a wasted draft.
3. **Draft:** `draft_reply` with optional `tone`, `length` (short/medium/long), a
   revision `note`, or `n` variants (1–3). The reply is written in the owner's voice
   and discloses affiliation — do not strip that.
4. **Hand it to the human:** show the draft + the permalink. They edit and send it
   themselves on the platform.
5. **Track:** after the human sends, `update_lead` → `contacted`. When there's an
   outcome, `won` or `lost`. Not a fit → `dismissed`. Good but not now → `saved`.
6. **Report honestly:** if `list_leads` returns nothing, say so. An honest zero beats
   a wall of non-buyers.

## Quick reference

| Tool | REST | Does |
|---|---|---|
| `list_projects` | `GET /api/v1/projects` | What's being monitored (keywords, sources) |
| `list_leads` | `GET /api/v1/leads` | Warm leads, filters: project_id/status/min_score/since/limit |
| `get_lead` | `GET /api/v1/leads/{id}` | Full post + score reason + current draft |
| `draft_reply` | `POST /api/v1/leads/{id}/draft` | Reply in the owner's voice (costs budget) |
| `update_lead` | `PATCH /api/v1/leads/{id}` | status: new/saved/dismissed/contacted/won/lost; draft_reply write-back ≤4000 chars |
| `get_activity` | `GET /api/v1/activity` | Recent monitoring runs |

Rate limits: 300 requests/hour per account; drafting 30/hour + the daily AI budget.
429 responses carry `Retry-After`.
