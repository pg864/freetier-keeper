# FreeTier Keeper 🛡️

**Never lose a free tier again.**

A single-page web app that helps students track every free quota they own —
AI API credits, free cloud servers, student perks, storage — with expiry
countdowns, reset-cycle calculation, and early-warning highlights, so free
resources don't silently expire or get reclaimed for inactivity.

Built for **Cosmo Hacks 2026** (College+ division · Tech for Student &
Community Life).

## The Problem

Students survive on free tiers: a Gemini API key here, a free cloud server
there, GitHub Student Pack, daily data credits… But every service has
different rules:

- Some quotas **reset daily / weekly / monthly** — use it or lose it.
- Some **expire** (API keys after a year, credits that must be redeemed in 90 days).
- Some get **reclaimed for inactivity** (free hosting deleted after 90 days
  without a login).

Nobody can keep all of that in their head. Free tiers quietly die, and
students only notice when something stops working.

## The Solution

FreeTier Keeper puts every free quota on one dashboard:

- **Quota cards** — service, provider, amount, period, notes/gotchas, usage bar
- **Expiry countdown** — "expires in 21 days", color-coded: green → amber
  (≤30 days) → red (≤7 days / expired), with urgent cards highlighted
- **Reset-cycle calculation** — give it a start/last-reset date and a cycle
  (daily/weekly/monthly); it computes the next reset date automatically
- **At-a-glance stats** — total tiers tracked, expiring within 30 days,
  already expired, resetting by tomorrow, ≥90% used up
- **Search & filter** — full-text search plus category chips
  (AI API / Cloud Server / Student Perk / Storage / Dev Tool)
- **Sort** — by expiry, next reset, name, or usage
- **Add / edit / delete** your own quotas, quick "+10% used" button
- **Local storage** — everything persists in `localStorage`; no account,
  no server, no data leaves the browser
- **Realistic demo data** — 10 preloaded examples based on real free tiers
  students actually use (Gemini, Z.AI, NVIDIA NIM, Cloudflare Workers,
  GitHub Student Pack, …), restorable anytime

## How to Run

No build step, no dependencies. Just open `index.html` in any modern browser:

```bash
# option 1: double-click index.html
# option 2: serve it
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Tech Stack

- Vanilla HTML / CSS / JavaScript — one self-contained `index.html`
- CSS custom properties, gradients, responsive grid, modal form, toast
- `localStorage` for persistence
- Date math for countdowns and reset cycles in pure JS

## AI Usage Disclosure

This project was built with AI assistance, as permitted by the Cosmo Hacks
rules. Specifically:

- The idea came from the author's real experience running an AI agent on
  free tiers only and repeatedly losing track of quotas, resets, and
  keep-alive rules.
- An AI coding assistant (Muse) helped write the HTML/CSS/JavaScript,
  generate the demo dataset structure, and draft this README, under the
  author's direction and review.
- The author can explain the code: the data model, the countdown/reset
  date calculations, rendering, filtering/sorting, and localStorage
  persistence are all plain, dependency-free JavaScript in `index.html`.

## Roadmap

- Browser notifications before expiry / keep-alive deadlines
- Import/export JSON to share quota lists with friends
- One-click "keep-alive" checklist (log in, check in, ping)
- Community template library of popular student free tiers
