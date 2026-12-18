# The puzzle supply

Every puzzle is generated ahead of time and stored, never drawn on request. This document covers how a puzzle gets from a draft to the morning it plays, and the rules that keep a late run, a bad draw or a missing approval from costing anyone a day.

## The game day

Every puzzle, streak and result is keyed to an integer game day, and every player worldwide rolls over at the same instant, 05:00 UTC. All day arithmetic is on UTC epoch milliseconds; nothing reads local time, which drifts across daylight saving changes.

## Three states

| State | Meaning |
| --- | --- |
| **Draft** | Generated and stored, waiting for a reviewer. |
| **Approved** | A reviewer signed it off at the admin page. Playable from the moment its day begins. |
| **Live** | Its day has arrived and a supply run has recorded the promotion. |

Readiness is read, never written. An approved puzzle plays from the start of its day whether or not the supply run has promoted it yet, so the minute between the boundary and the run, a late run or a skipped one costs nobody a puzzle. Approving a day that has already arrived promotes it at once, so a late approval doesn't wait for tomorrow's run.

A day nobody approved is controlled by one switch in the play code. While traffic is small it is on, and the day serves its draft: a draft is a generated puzzle that passed the generator's checks, and a day with a puzzle beats a day without one. Turned off, review is a gate again, and an unapproved day is unavailable. A day with no puzzle at all is unavailable either way. Unavailable is a state the home page shows, never an error.

## The supply runs

Two runs a day, at 05:01 and 05:31 UTC, called by the account's shared scheduler Worker through a service binding. The free plan allows five Cron Triggers per account, so the account's scheduled jobs share one trigger, held by that scheduler Worker.

Each run:

1. Checks its bearer token before any database work. An unset token is a misconfiguration and the route answers with an error rather than running open. The comparison is constant-time.
2. Promotes every game's approved puzzles up to today. Promotion is a cheap update and both runs do it for every game, so a failed first run is covered by the second.
3. Drafts the next 14 days for its own games, for any day that has none.

Generation is split between the two runs, each game in exactly one. A Worker request gets 10 ms of CPU, and six games' first draws in one run measured about 9 ms. The split is chosen by what each game's first draw costs, measured by a script, so the two runs carry about the same; splitting by name order had put the three heaviest games in one run at 8.7 ms of its 10. Each run also has a cap on how many puzzles it generates, which has to stay above the number of games in the run so the 14-day window never shrinks. Tests check both sums against the Worker config.

Drafts can also be generated from a laptop with `npm run generate:puzzles`, which runs the same generator after the par gate.

## Seeds and repeats

A daily's seed is its integer game day, read as a position in the game's shuffled answer ordering. That is what guarantees consecutive days never repeat an answer. A date string would fall through to the generator's hash path and quietly lose the guarantee, so nothing builds a daily seed any other way.

A reviewer who wants a different puzzle for a day regenerates it. The same day under the same seed is the same answer forever, so a regenerate uses a numbered revision of the seed, which the generator hashes to a uniform position. A hashed draw could land on an answer another day already has, so the revision advances until its answer is one no stored puzzle of that game holds, past or future. Every draw, canonical or revised, is checked against the game's stored answers; that one rule keeps the no-repeat guarantee whole from both sides.

Some games choose their dailies by rule rather than position:

- **Outlier and Hivemind** each draw five prompts against the history of both games' dailies: a prompt never appears in both within 60 days, and a game repeats its own oldest prompts first.
- **Keystone** draws three two-clue rounds, one three-clue round and one closest-word round, each type's never-used rounds first and then its least recently used.

## Review

The admin page lists every upcoming answer, so every entry point to it fails closed:

- An unset or empty allowlist means nobody.
- Anyone not on it, signed out included, gets the 404 page, so the page's existence isn't confirmed to a visitor who guesses the URL.
- The gate runs on the page and on each server action separately, because a server action can be called by anyone who learns its id, whatever page it appears on.

## The build gate

The bundled lists are checked before every build. `npm run build` re-derives each game's bundled list, par table and bank index in check mode and fails if any is stale. For Cipher it also fails on a word from the blocklist (blocked words are never answers but are still accepted as guesses) or an answer over its par budget. Because every bundled list carries its par table, the runtime never runs a solver.
