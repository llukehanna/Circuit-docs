# Circuit: file structure

Every tracked file in the private source repository, 649 in all, as of the current main branch. Directories deeper than three levels, and long lists of files, are summarized.

```
├── docs/
│   └── concepts/
│       └── game-bank.md
├── migrations/
│   ├── 0001_init.sql
│   ├── 0002_play_hints.sql
│   ├── 0003_games_enabled_default.sql
│   ├── 0004_username_case_insensitive.sql
│   ├── 0005_drop_streaks.sql
│   ├── 0006_warm_accents.sql
│   ├── 0007_abacus.sql
│   ├── 0008_atlas.sql
│   ├── 0009_cipher_five_letters.sql
│   ├── 0010_fathom.sql
│   ├── 0011_doublets.sql
│   ├── 0012_hardwood.sql
│   └── … and 10 more files
├── public/
│   ├── icons/
│   │   ├── icon-192.png
│   │   └── icon-512.png
│   ├── _headers
│   └── favicon.ico
├── scripts/
│   ├── fathom/
│   │   ├── briefs/
│   │   │   ├── adjudicate.md
│   │   │   ├── blind.md
│   │   │   ├── draft.md
│   │   │   ├── judge.md
│   │   │   ├── research.md
│   │   │   ├── review.md
│   │   │   ├── screen.md
│   │   │   ├── units.md
│   │   │   └── verify.md
│   │   ├── build-questions.ts
│   │   ├── score-blind.ts
│   │   └── seed-questions.ts
│   ├── icons/
│   │   └── app-icon.svg
│   ├── keystone/
│   │   ├── briefs/
│   │   │   ├── adjudicate.md
│   │   │   ├── blind.md
│   │   │   ├── board.md
│   │   │   ├── closest-review.md
│   │   │   ├── clues.md
│   │   │   ├── review.md
│   │   │   └── seed.md
│   │   ├── blind.ts
│   │   ├── build-rounds.ts
│   │   ├── build-vocab.ts
│   │   ├── candidates.ts
│   │   ├── closest.ts
│   │   ├── measure.ts
│   │   ├── review.ts
│   │   ├── seed-rounds.ts
│   │   ├── seed-vocab.ts
│   │   ├── sources.ts
│   │   ├── vocab-file.ts
│   │   ├── vocab.ts
│   │   └── wordnet.ts
│   ├── abacus-equations.ts
│   ├── backfill-play-keys.ts
│   ├── build-category-bank.ts
│   ├── category-wikidata.ts
│   ├── cipher-word-lists.ts
│   ├── db.sh
│   ├── deploy.sh
│   ├── fetch-atlas-facts.ts
│   ├── fetch-category-norms.ts
│   ├── fetch-category-wikidata.ts
│   ├── fetch-fathom-quantities.ts
│   ├── fetch-hardwood-players.ts
│   └── … and 18 more files
├── src/
│   ├── app/
│   │   ├── (home)/
│   │   │   ├── loading.tsx
│   │   │   └── page.tsx
│   │   ├── admin/
│   │   │   ├── puzzles/ (2 files)
│   │   │   └── gate.ts
│   │   ├── api/
│   │   │   ├── auth/ (4 files)
│   │   │   ├── cron/ (1 file)
│   │   │   └── play/ (1 file)
│   │   ├── play/
│   │   │   └── [game]/ (5 files)
│   │   ├── profile/
│   │   │   ├── loading.tsx
│   │   │   └── page.tsx
│   │   ├── signin/
│   │   │   ├── username/ (1 file)
│   │   │   └── page.tsx
│   │   ├── apple-icon.png
│   │   ├── global-not-found.tsx
│   │   ├── globals.css
│   │   ├── icon.svg
│   │   ├── icon1.png
│   │   ├── layout.tsx
│   │   ├── loading.tsx
│   │   ├── manifest.ts
│   │   └── robots.ts
│   ├── components/
│   │   ├── auth/
│   │   │   └── GoogleButton.tsx
│   │   ├── game/
│   │   │   ├── AtlasBoard.tsx
│   │   │   ├── Board.tsx
│   │   │   ├── BoardSkeleton.tsx
│   │   │   ├── BoardStatus.tsx
│   │   │   ├── CategoryBoard.tsx
│   │   │   ├── DoubletsBoard.tsx
│   │   │   ├── FathomBoard.tsx
│   │   │   ├── FathomNapkin.tsx
│   │   │   ├── GuessesLeft.tsx
│   │   │   ├── HardwoodBoard.tsx
│   │   │   ├── HowToPlay.tsx
│   │   │   ├── Keyboard.tsx
│   │   │   └── … and 11 more files
│   │   ├── home/
│   │   │   ├── Countdown.tsx
│   │   │   ├── GameIndex.tsx
│   │   │   ├── NextUp.tsx
│   │   │   └── TodayFigure.tsx
│   │   ├── result/
│   │   │   ├── Distribution.tsx
│   │   │   ├── HistoryStrip.tsx
│   │   │   ├── ResultActions.tsx
│   │   │   ├── ResultHero.tsx
│   │   │   ├── ResultScreen.tsx
│   │   │   └── ResultStats.tsx
│   │   └── ui/
│   │       ├── BigFigure.tsx
│   │       ├── Button.tsx
│   │       ├── Calendar.tsx
│   │       ├── Dot.tsx
│   │       ├── Flame.tsx
│   │       ├── GamesMenu.tsx
│   │       ├── HeaderAccount.tsx
│   │       ├── MiniBoard.tsx
│   │       ├── NavLink.tsx
│   │       ├── SectionHead.tsx
│   │       ├── SiteHeader.tsx
│   │       ├── StatTile.tsx
│   │       └── … and 4 more files
│   ├── data/ (answer banks, word lists and puzzle data: 245 files, names not listed)
│   ├── lib/
│   │   ├── engines/
│   │   │   ├── attribute/ (2 files)
│   │   │   ├── category/ (6 files)
│   │   │   ├── deduction/ (6 files)
│   │   │   ├── entity/ (4 files)
│   │   │   ├── estimation/ (1 file)
│   │   │   ├── keystone/ (2 files)
│   │   │   ├── path/ (2 files)
│   │   │   ├── proximity/ (1 file)
│   │   │   ├── par-table.ts
│   │   │   ├── seed.ts
│   │   │   └── types.ts
│   │   ├── games/
│   │   │   ├── abacus-config.ts
│   │   │   ├── abacus-equation.ts
│   │   │   ├── abacus.ts
│   │   │   ├── atlas-config.ts
│   │   │   ├── atlas.ts
│   │   │   ├── category.ts
│   │   │   ├── cipher-config.ts
│   │   │   ├── cipher.ts
│   │   │   ├── doublets-config.ts
│   │   │   ├── doublets-moves.ts
│   │   │   ├── doublets.ts
│   │   │   ├── fathom-calc.ts
│   │   │   └── … and 16 more files
│   │   ├── identity/
│   │   │   ├── admin.ts
│   │   │   ├── device.ts
│   │   │   ├── google.ts
│   │   │   ├── player.ts
│   │   │   └── session.ts
│   │   ├── play/
│   │   │   ├── actions.ts
│   │   │   ├── fresh.ts
│   │   │   ├── generation.ts
│   │   │   ├── http.ts
│   │   │   ├── next-up.ts
│   │   │   ├── repair.ts
│   │   │   ├── repository.ts
│   │   │   ├── session-state.ts
│   │   │   ├── standing.ts
│   │   │   ├── unlimited.ts
│   │   │   └── view.ts
│   │   ├── scoring/
│   │   │   ├── normalize.ts
│   │   │   ├── rotation.ts
│   │   │   └── streak.ts
│   │   ├── ui/
│   │   │   └── colour.ts
│   │   ├── cron.ts
│   │   ├── day.ts
│   │   ├── db.ts
│   │   ├── isolate-memo.ts
│   │   ├── page-data.ts
│   │   ├── probe-paths.ts
│   │   ├── share.ts
│   │   ├── supply-runs.ts
│   │   └── timing.ts
│   ├── move-kit/
│   │   ├── banner.ts
│   │   ├── bundle.ts
│   │   ├── config.ts
│   │   ├── handler.ts
│   │   ├── index.ts
│   │   ├── pages.ts
│   │   ├── replacement-sw.ts
│   │   └── safe-path.ts
│   ├── styles/
│   │   └── tokens.css
│   └── move-config.ts
├── tests/
│   ├── app/
│   │   ├── admin-puzzles.test.ts
│   │   ├── archive-page.test.tsx
│   │   ├── home.test.tsx
│   │   ├── icons.test.ts
│   │   ├── layout-transition.test.tsx
│   │   ├── loading.test.tsx
│   │   ├── play-error.test.tsx
│   │   ├── play-frame.test.tsx
│   │   ├── play-page.test.tsx
│   │   ├── robots.test.ts
│   │   └── signin-page.test.tsx
│   ├── components/
│   │   ├── atlas-board.test.tsx
│   │   ├── board.test.tsx
│   │   ├── calendar.test.tsx
│   │   ├── category-board.test.tsx
│   │   ├── client-refusals.test.ts
│   │   ├── doublets-board.test.tsx
│   │   ├── fathom-board.test.tsx
│   │   ├── fathom-napkin.test.tsx
│   │   ├── game-rules.test.ts
│   │   ├── guesses-left.test.tsx
│   │   ├── hardwood-board.test.tsx
│   │   ├── how-to-play.test.tsx
│   │   └── … and 4 more files
│   ├── db/
│   │   ├── helpers.ts
│   │   └── migrate.test.ts
│   ├── engines/
│   │   ├── attribute/
│   │   │   └── attribute.test.ts
│   │   ├── category/
│   │   │   ├── engine.test.ts
│   │   │   ├── match-once.test.ts
│   │   │   └── match.test.ts
│   │   ├── deduction/
│   │   │   ├── evaluate.test.ts
│   │   │   ├── fixture-words.ts
│   │   │   ├── generate.test.ts
│   │   │   ├── hints.test.ts
│   │   │   ├── par-gate.test.ts
│   │   │   ├── par-table.test.ts
│   │   │   └── solver.test.ts
│   │   ├── entity/
│   │   │   ├── feedback.test.ts
│   │   │   ├── geo.test.ts
│   │   │   └── solver.test.ts
│   │   ├── estimation/
│   │   │   └── score.test.ts
│   │   ├── keystone/
│   │   │   ├── fixture.ts
│   │   │   └── score.test.ts
│   │   ├── path/
│   │   │   └── graph.test.ts
│   │   ├── proximity/
│   │   │   └── borders.test.ts
│   │   └── seed.test.ts
│   ├── games/
│   │   ├── abacus-generate.test.ts
│   │   ├── abacus.test.ts
│   │   ├── atlas.test.ts
│   │   ├── category.test.ts
│   │   ├── cipher-generate.test.ts
│   │   ├── cipher.test.ts
│   │   ├── doublets.test.ts
│   │   ├── fathom-calc.test.ts
│   │   ├── fathom-legacy-snapshot.json
│   │   ├── fathom-questions.test.ts
│   │   ├── fathom.test.ts
│   │   ├── freshness.test.ts
│   │   └── … and 4 more files
│   ├── helpers/
│   │   ├── link-mock.ts
│   │   └── server-tree.ts
│   ├── identity/
│   │   └── claim.test.ts
│   ├── lib/
│   │   ├── day.test.ts
│   │   ├── isolate-memo.test.ts
│   │   ├── marks.test.ts
│   │   ├── next-up.test.ts
│   │   ├── share.test.ts
│   │   └── timing.test.ts
│   ├── play/
│   │   ├── api.test.ts
│   │   ├── atlas-api.test.ts
│   │   ├── category-api.test.ts
│   │   ├── category-db.test.ts
│   │   ├── category-generation.test.ts
│   │   ├── cron-isolation.test.ts
│   │   ├── doublets-api.test.ts
│   │   ├── fathom-api.test.ts
│   │   ├── fathom-db.test.ts
│   │   ├── fresh-db.test.ts
│   │   ├── fresh.test.ts
│   │   ├── hardwood-api.test.ts
│   │   └── … and 10 more files
│   ├── scoring/
│   │   ├── normalize.test.ts
│   │   ├── rotation.test.ts
│   │   └── streak.test.ts
│   ├── scripts/
│   │   ├── fixtures/ (test fixtures: 4 files, names not listed)
│   │   ├── backfill-play-keys.test.ts
│   │   ├── category-agreement.test.ts
│   │   ├── category-bank.test.ts
│   │   ├── category-boards.test.ts
│   │   ├── category-wikidata-mechanisms.test.ts
│   │   ├── category-wikidata.test.ts
│   │   ├── fathom-questions.test.ts
│   │   ├── hardwood-fetch.test.ts
│   │   ├── keystone-bank.test.ts
│   │   ├── keystone-closest.test.ts
│   │   ├── keystone-drafting.test.ts
│   │   ├── keystone-review.test.ts
│   │   └── … and 6 more files
│   ├── ui/
│   │   ├── accents.test.ts
│   │   ├── primitives.test.tsx
│   │   ├── system.test.ts
│   │   └── tokens.test.ts
│   ├── worker/
│   │   ├── move-config.test.ts
│   │   └── probe-paths.test.ts
│   └── setup.ts
├── .env.example
├── .gitignore
├── README.md
├── custom-worker.ts
├── next.config.ts
├── open-next.config.ts
├── package-lock.json
├── package.json
├── postcss.config.mjs
├── tsconfig.json
├── tsconfig.worker.json
├── vitest.config.ts
└── wrangler.jsonc
```
