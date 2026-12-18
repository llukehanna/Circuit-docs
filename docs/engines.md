# Engines

Ten games is not ten builds. Each game runs on an engine, and the engines are what the code invests in: once an engine exists, a new dataset with the right shape is a new game. This document lists the engines, the games on each, and what they share.

## The engines

| Engine | What it does | Games |
| --- | --- | --- |
| **Deduction** | A fixed-length answer; each guess gets a hit, near or miss mark per position. | Cipher (letters), Abacus (digits and operators) |
| **Attribute comparison** | Guess an entity; each guess reveals how its attributes compare with the answer's: a match, close, higher or lower, or a direction. | Atlas (countries), Hardwood (NBA players) |
| **Proximity** | Guess a place; each guess is coloured by how near its border comes to the answer. | Meridian |
| **Estimation** | One number per question, scored by how far off it is. | Fathom |
| **Path** | Walk from a start word to a target one step at a time along an adjacency graph; par is the shortest path. | Doublets |
| **Category** | Five prompts a round, each answered once against the clock, scored by how rare the answer is or how high it stands on a board. | Outlier (rarer scores more), Hivemind (popular scores more) |
| **Keystone** | Five rounds a day, one word each, scored from a table of graded answers the round carries. | Keystone |

Outlier and Hivemind are the clearest case for the design: the same engine and the same kind of content, with the scoring turned around.

## What every game shares

A game is a discriminated union on its engine. The engines share an answer payload and nothing else: not a feedback shape, not a board width, not a hint ladder. What every game does provide:

- **Which guesses are legal.** Cipher looks the word up, Abacus checks the arithmetic, Atlas asks whether the guess names a country. Same question, different authority.
- **Which guesses are playable on this board.** Most games don't care what has already been played. Fathom's three questions are answered one each and strictly in order. A Doublets move must be one letter from the start word or a word already on the ladder.
- **What a guess reveals.** For most engines that is a function of the puzzle and the guess alone. For a ladder it depends on which word on the ladder the move was made from.
- **A raw score and a par.** Deduction, attribute and proximity games score a whole number of guesses. Estimation scores a distance, so its raw score and par are real numbers.

The engines are pure modules: no framework, HTTP or database imports. Only two hooks reach the database: one that loads a round's content from Postgres (the category games, Keystone, and Fathom's newer questions) and one that checks a Keystone guess against a vocabulary table.

## Par

Par is a pure function of the answer and the answer list, computed by each engine's reference solver: the length of the solver's guess sequence. A Worker isolate starts cold, and an unlimited draw can generate several puzzles in one request, so par and difficulty are not computed at play time. A build script writes a par table for each bundled list, and the runtime reads it. A table lookup and a live solve agree exactly, so a puzzle row written from either is the same row.

For deduction games the par gate trims the answer list itself. On an unfiltered dictionary a few percent of words have par over the guess budget (rhyme families, where a dozen words differ in one letter and no guess separates them in time). Those words can't be puzzles, so the gate removes them. Removing a word changes the list every other par was computed against, so the gate repeats until a pass drops nothing.

## The cross-game scale

Games emit incompatible raw scores (guesses used, a multiple off, points). The platform, not the engines, turns a result into one common unit in two steps:

1. **Distance from par**, signed so that positive is always better than par, whichever way the game scores.
2. **Normalised** by the game's own historical spread, so it reads as "how many typical spreads better or worse than par", which means the same thing in every game.

Each engine declares its own starting spread for the days before a game has history of its own.

## Content rules

Every game gets its own name, grid, palette and board language. Factual data (country facts, player stats) is used; logos, team marks and word lists lifted from other games are not. The word lists are derived from SCOWL, and nothing is taken from any other word game.
