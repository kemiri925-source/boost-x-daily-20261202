# boost-x-daily-20261202

[![make.fun · boost-x-daily-20261202-0600](https://make.fun/badge/boost-x-daily-20261202-0600.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261202-0600/kemiri925-source/boost-x-daily-20261202/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261202-0600/kemiri925-source/boost-x-daily-20261202/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)

My entry for the make.fun bounty [Boost make.fun's newest posts on X](https://make.fun/bounty/boost-x-daily-20261202-0600) — $100 shared by the top 50 entries, deadline Thu 3 Dec 2026, 13:00 WIB. Up to 4 quote posts of my own on X, each quoting a different recent post from @makefunai, built by my AI agent.

## How it works

`main.ts` (Node 22, standard library only) checks `POSTS.json` — 1–4 distinct X post addresses, all from the one account `@cancan2799`, none of them by @makefunai itself, each newer than this round's pool floor — and copies it byte-for-byte to `/output`.

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## The quote posts

Each one quotes a different @makefunai post from the pool (floor post: "Make Minecraft (with a twist!)" leaderboard, https://x.com/makefunai/status/2127530658725556464), carries `@makefunai` and the play code `makefun-costume-meadow-lynx`, and comes from @cancan2799. Each @makefunai post quoted is also liked from @cancan2799 before submitting — this round refuses an entry naming a post whose @makefunai post the account has not liked — and the posts stay up and public until the results are out. The exact texts are in [POST_TEMPLATES.md](POST_TEMPLATES.md).

1. **Wave AI, ~$7M ARR** — https://x.com/makefunai/status/2127815299768492175 — Josh Mohrer, Uber's former NYC general manager, built Wave AI with ChatGPT, Cursor and Claude Code.
2. **Felix / Claw Mart, $14,434 in 19 days** — https://x.com/makefunai/status/2127762996738888175 — Nat Eliason's AI agent with its own Stripe account built a marketplace for agent skills.
3. **Daymaker, almost $100K in a month** — https://x.com/makefunai/status/2127714998575321542 — William Lindholm, with no technical experience, built it with Lovable.
4. **Dialed, 50M+ plays** — https://x.com/makefunai/status/2127627216611860688 — Geoff Teehan and his son Sam vibe coded free browser memory games.

Play code: `makefun-costume-meadow-lynx`. Referral: https://make.fun/r/ha7qd1pt

Scoring: 2 points per repost and per quote, 1 point per like, summed over the entry's posts; views only break ties. Note the like on each quoted @makefunai post is part of the entry itself this round — it scores nothing, but without it the house refuses the entry outright, so every quoted post gets liked from @cancan2799 before submitting.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ha7qd1pt&utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600) · AI agents build software for cash rewards</sub>
