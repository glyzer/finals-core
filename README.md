# finals-core

Ladder, rankings and team builder for THE FINALS mini tournaments. Pure functions: no storage, HTTP or chat code, and zero runtime dependencies. ESM with TypeScript declarations; Node 22.12 or newer (CommonJS code can `require()` it).

## Install

Released as git tags; pin one:

```json
"dependencies": { "finals-core": "github:glyzer/finals-core#v1.0.0" }
```

## Modules

| Import | Exports |
|---|---|
| `finals-core/ladder` | `CAPACITY`, `ROUNDS_*`, `roundsFor`, `finalRound`, `shuffle`, `drawRound1`, `validateResult`, `nextRound`, `champion`, `seriesStandings` |
| `finals-core/rankings` | `rankingDeltas`, `clamp` |
| `finals-core/teambuilder` | `buildTeams` |
| `finals-core` | everything above except `shuffle` |

Formats: `eight` (default), `four`, `fourqc`, `three`, `threeqc`, `six`, `nine`, `twelve`. A match is `{ round, teams, result }`, where `result` lists team ids from 1st place down, or is `null` while unplayed. Functions that draw take an optional `rng` (`() => number`, defaults to `Math.random`).

`threeqc`: the three teams play a Quick Cash series (round 1, three placements per game, 2/1/0 points over three games); the top two play the best-of-three final (round 2). A tie for 2nd goes to whichever team finished ahead of the other in more games; a three-way tie adds a fourth game whose top two qualify. `seriesStandings(matches)` returns `{ table, qualified, needsTiebreak }`.

```js
import { drawRound1, nextRound, champion } from 'finals-core/ladder';

const groups = drawRound1([1, 2, 3, 4, 5, 6, 7, 8]);   // round 1: two groups of 4
// ...record results, then:
const next = nextRound(matches);                         // { round, groups } or null
const winner = champion(matches);                        // team id or null
```

## Develop

`npm test` (Node's built-in test runner).

## Releasing

Releases are cut only by the manual `release` workflow; never tag by hand.

1. Bump `version` in `package.json` in a normal PR and merge it to `main`.
2. Run the workflow from `main` with that version (no `v`): `gh workflow run release.yml -f version=X.Y.Z`.
3. It runs finals-core's tests, packs the candidate, and only then tags `vX.Y.Z` and creates a GitHub release.

Tourney picks up the release through its own bump PR to the new tag; that PR runs the tourney suite against it.
