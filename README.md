# Circuit

> **Source is private.** This repository documents Circuit: what it does, how it is built, its design docs and its file structure ([STRUCTURE.md](STRUCTURE.md)). The code itself is not published, because the repository holds every answer bank. Live at [circuit.lukehanna.com](https://circuit.lukehanna.com) · Write-up at [lukehanna.com](https://lukehanna.com/work/circuit).

Ten daily puzzle games on one site, with one streak across all of them: Cipher, Abacus, Atlas, Doublets, Fathom, Hardwood, Hivemind, Keystone, Meridian and Outlier. Every puzzle is drafted ahead of time and stored, never drawn on request. Anyone can play from the first tap; signing in with Google keeps the streak beyond the browser. Live at [circuit.lukehanna.com](https://circuit.lukehanna.com).

![Circuit's Today page: a Next up panel, today's progress and streak, and the start of the games list](.github/screenshot.webp)

## The games

| Game | What you do | Engine |
| --- | --- | --- |
| **Cipher** | Find the hidden five-letter word in 6 guesses. Each letter is marked in the right spot, in the word, or not in it. Up to 3 hints, one letter each. | Deduction |
| **Abacus** | Find the hidden 8-character equation in 6 guesses. Multiply and divide are worked out before add and subtract. | Deduction |
| **Atlas** | Guess the mystery country in 6 tries. Each guess shows that country's facts, coloured by how they compare, with arrows toward the answer. | Attribute comparison |
| **Hardwood** | Guess the mystery NBA player in 8 tries. Each guess shows six clues: height, rookie year, position, country, last team and conference. | Attribute comparison |
| **Meridian** | Find the mystery country, in as many guesses as you need. Each guess is coloured on a globe by how close its border comes to the answer. | Proximity |
| **Fathom** | Napkin math: estimate the answers to 3 questions, one try each. Scored by how many orders of magnitude off you are, averaged. A Napkin for notes and sums costs nothing. | Estimation |
| **Doublets** | Turn the start word into the target one letter at a time, every step a real word, in 10 moves or fewer. Any word already on the ladder can be changed. | Path |
| **Keystone** | Five rounds a day. Each shows clue words; type the one word that links them, one guess per round. The last round asks for the closest word in meaning instead. Strong links score up to 1,000; hints cost points. | Keystone |
| **Outlier** | Five prompts, 60 seconds each. Rarer answers score more, up to 100. Small typos are fine. | Category |
| **Hivemind** | Five prompts, 60 seconds each. Popular answers score more: the top answer on a board of 10 scores 100, the tenth 30, an answer that fits but isn't on the board 10. | Category |

The engines are what the code invests in; a game is an engine plus its data. Cipher and Abacus share one engine, Atlas and Hardwood another, Outlier and Hivemind a third. See [docs/engines.md](docs/engines.md).

![Cipher with four guesses left, a refused guess and the Hint button](.github/cipher.webp)

## Modes

Every game has three:

- **Daily**: the same puzzle for everyone, released at 05:00 UTC.
- **Unlimited**: a generated puzzle whenever you want one. It serves answers you haven't met until you've met them all, then the one you met longest ago, and never one reserved for today or an upcoming daily.
- **Archive**: any past daily. Finishing a missed day from the archive can repair the streak (below).

## One streak

There is one streak, site-wide, and finishing any one daily keeps it going. Per game, the equivalent figure is consistency ("played 47 of the last 50"), never called a streak. Miss a day and the streak survives if you finish that day's puzzle from the archive within 48 hours of its start, up to twice in any 30 days. A repaired day is marked as repaired. A hinted solve counts as a completed day.

Nothing about the streak is stored. It is derived from the stored plays every time it is read, so the home page, the profile and the result card all show the same figure.

Games give scores that can't be compared: guesses used, a factor off, points. Every puzzle ships with a par, computed by a reference solver and capped, which sets its difficulty and lets results be compared across games. The solved screen shows the result as one large figure, your last 30 days of that game, your streak, and how you compare with everyone else today. That comparison appears only once 10 players have finished the puzzle; before that, nothing is shown in its place.

Signed in, the home page puts your rotation first: the games you finished on any of the last 7 days.

## The puzzle supply

Each puzzle moves through three states: a **draft** until a reviewer approves it on the admin page, **approved** until its day arrives, and **live** from then on.

- A supply run at 05:01 UTC, one minute after the day turns, promotes everything approved up to today and drafts the next 14 days for any game that has none. A second run at 05:31 promotes again, so a failed first run is covered. Generation is split between the two runs, each game in exactly one, to stay inside the per-request CPU limit.
- An approved puzzle is playable from the moment its day begins. The run's promotion to live records that rather than causing it, so a late or missed run costs nobody a puzzle.
- Approving a day that has already arrived promotes it at once.
- A day with no puzzle at all is shown as unavailable, a state on the home page rather than an error.
- During the current period a switch in the play code serves a day's draft when nobody approved it, so review catches a bad puzzle rather than gating it. Turned off, an unapproved day is unavailable.

The admin review page lists every upcoming answer, so it fails closed: an unset allowlist means nobody, and anyone not on it, signed out included, gets the 404 page. The gate runs on the page and on every server action. The supply route refuses any call without its bearer token and does no database work before checking it.

Daily seeds are deterministic, so the same day always draws the same puzzle and consecutive days never repeat an answer. A reviewer who wants a different puzzle for a day gets a numbered revision, which advances until it lands on an answer no stored puzzle of that game holds. Outlier and Hivemind choose their five prompts against the history of both games: a prompt never appears in both games' dailies within 60 days. Keystone's daily is three two-clue rounds, one three-clue round and one closest-word round, unused rounds first.

See [docs/puzzle-supply.md](docs/puzzle-supply.md).

## Content and review

Ten games a day for months is a lot of content. Agents drafted the questions, a pipeline checked them, and reviewers who hadn't seen the answers sampled them against bars set before the results came in.

| Gate | Bar | First result | Shipped on |
| --- | --- | --- | --- |
| Keystone word vectors (bridge rounds) | 40% accepted | 29.7% (GloVe); 32.9% (ConceptNet Numberbatch) | drafted boards of graded answers instead |
| Keystone final review, recall / within-one | 0.90 / 0.90 | 0.82 / 0.87 | 0.96 / 0.94 after widening the boards |
| Fathom, enjoyed in a sample of 40 | 32 | 24 | 31; shipped by decision |

The Keystone bank holds 806 rounds; only the closest-word rounds kept GloVe scoring. Of 737 Fathom questions drafted, 116 shipped after research, blind estimates, checking every source against the opened page, and a screen for napkin math. Every question a reviewer didn't enjoy was cut.

The build refuses to ship a bad bank. `npm run build` first re-derives every bundled list and par table in check mode and fails if any is stale; for Cipher it also fails on a word from the blocklist (blocked words are never answers but are still accepted as guesses) or an answer over its par budget.

## Accounts

A first visit creates an anonymous player with a server-generated device id and sets a signed session cookie. Claiming the player with Google keeps the same history and makes the streak outlive the browser. A cookie that verifies but is getting old is re-issued, so only a year of absence loses an anonymous history.

## Architecture

- **Next.js 16** (App Router, server components, server actions), **React 19** and **TypeScript**, running on **Cloudflare Workers** through the OpenNext adapter. A small custom Worker entry wraps OpenNext's generated worker.
- **Postgres** on Neon, reached through Hyperdrive, with `postgres.js`.
- **Tailwind CSS 4**; **d3-geo** and `world-atlas` for Meridian's globe.
- The game engines are pure modules with no HTTP and no database. Each game is a config and an engine binding. The module that carries the answer lists is never imported by a client component; client code reads a separate layouts module that holds no content.
- Fathom's and Keystone's question text and Outlier's and Hivemind's answers live in Postgres. Only indexes, par tables and the attribute games' fact tables are bundled, so the runtime never runs a solver.
- The supply runs are called once a day by the account's shared scheduler Worker, through a service binding, at 05:01 and 05:31 UTC. Circuit has no Cron Trigger of its own.

### Free tiers as the design brief

Circuit runs on Cloudflare Workers Free and Neon Free.

- A request gets 10 ms of CPU, and the gzipped Worker stays under 2,050 KiB.
- The CPU cap applies to supply runs too: six games' first draws in one run measured about 9 ms, which is why generation is split across two runs.
- The games list and today's live set are remembered per isolate for 60 seconds.
- OpenNext copies every `.env` file it finds into the bundle as fallback values, so a plain deploy could ship a laptop's secrets as production's defaults. The deploy script blanks them before upload, so a missing secret fails closed. It also migrates the production database before it builds, so a deploy never serves code ahead of its schema; a failed migration stops the deploy and the current version stays live.

## Testing

117 test files, run with **Vitest**:

- Unit tests for the engines, scoring, streak and repair arithmetic, and par tables.
- Database tests against a real Postgres in a disposable Docker container, with the schema dropped between files.
- jsdom component tests for every board, the result screen and the pages.
- Tests for the content scripts: the drafting, review and bank builders behind Keystone, Fathom, Outlier and Hivemind.

The rules copy shown to players is pinned to the engines by a test, so a number in a how-to-play card can't drift from the game.

| Command | What it does |
| --- | --- |
| `npm run dev` | The app on localhost:3000 |
| `npm test` | The whole suite, against the Docker Postgres from `npm run db:up` |
| `npm run typecheck` | Checks the app and the Worker entry |
| `npm run build` | Re-checks every bundled bank and par table, then `next build` |
| `npm run generate:puzzles` | Drafts upcoming days from a laptop |
| `npm run preview` | The built Worker, locally |
| `npm run deploy` | Migrate production, build, deploy |

## Status

Live and free to play. All ten games play daily, unlimited and archive. The games keep changing after launch without breaking anyone's day: a play begun on an older version of a game finishes on it. There are no usage numbers worth citing yet, and Fathom's 116-question bank is due a top-up before its first repeats come round.

## Credits

Word lists derived from [SCOWL](http://wordlist.aspell.net/) by Kevin Atkinson. Country shapes and coordinates from [Natural Earth](https://www.naturalearthdata.com/) (public domain). Fathom's original figures from the World Bank. Player data from Wikidata, with careers from English Wikipedia. Hivemind's boards are checked against Banks and Connell's category production norms. Keystone's closest-word rounds use GloVe and Open English WordNet.
