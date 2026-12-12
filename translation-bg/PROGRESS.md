# Translation progress (2024 → bg)

Source: `packages/5e-database/src/2024/en/`. Output: `packages/5e-database/src/2024/bg/`.
Records and size are of the English file. Status: `todo` → `in progress` → `done` (tests pass) → `reviewed`.
Big files are done in batches; put the last finished `index` range in notes.

| # | file | records | size | status | notes |
|---|------|--------:|-----:|--------|-------|
| 1 | `5e-SRD-Ability-Scores.json` | 6 | 3.4 KB | todo | a partial file already exists in `bg/` (only `str.full_name`), uncommitted; review when starting |
| 2 | `5e-SRD-Skills.json` | 18 | 5.5 KB | todo |  |
| 3 | `5e-SRD-Conditions.json` | 15 | 8.0 KB | todo |  |
| 4 | `5e-SRD-Damage-Types.json` | 13 | 1.9 KB | todo |  |
| 5 | `5e-SRD-Magic-Schools.json` | 8 | 1.3 KB | todo |  |
| 6 | `5e-SRD-Weapon-Mastery-Properties.json` | 8 | 2.8 KB | todo |  |
| 7 | `5e-SRD-Weapon-Properties.json` | 10 | 3.8 KB | todo |  |
| 8 | `5e-SRD-Alignments.json` | 10 | 3.6 KB | todo |  |
| 9 | `5e-SRD-Languages.json` | 19 | 2.9 KB | todo |  |
| 10 | `5e-SRD-Equipment-Categories.json` | 30 | 82.2 KB | todo | only `name` is text (`equipment` is references) |
| 11 | `5e-SRD-Species.json` | 9 | 9.7 KB | todo |  |
| 12 | `5e-SRD-Subspecies.json` | 24 | 16.6 KB | todo |  |
| 13 | `5e-SRD-Backgrounds.json` | 4 | 15.8 KB | todo |  |
| 14 | `5e-SRD-Feats.json` | 17 | 9.7 KB | todo |  |
| 15 | `5e-SRD-Proficiencies.json` | 74 | 34.5 KB | todo |  |
| 16 | `5e-SRD-Traits.json` | 68 | 54.9 KB | todo |  |
| 17 | `5e-SRD-Poisons.json` | 14 | 6.1 KB | todo |  |
| 18 | `5e-SRD-Equipment.json` | 182 | 195.4 KB | todo | batches |
| 19 | `5e-SRD-Classes.json` | 12 | 190.6 KB | todo | batches |
| 20 | `5e-SRD-Subclasses.json` | 12 | 32.6 KB | todo |  |
| 21 | `5e-SRD-Features.json` | 232 | 184.5 KB | todo | batches |
| 22 | `5e-SRD-Levels.json` | 287 | 194.9 KB | todo | batches; only `name` is text |
| 23 | `5e-SRD-Magic-Items.json` | 277 | 323.2 KB | todo | batches |
| 24 | `5e-SRD-Spells.json` | 339 | 528.1 KB | todo | batches |
| 25 | `5e-SRD-Monsters.json` | 341 | 1.33 MB | todo | batches; largest file; nested `actions` etc. must be copied whole (see AGENT.md) |
| | **total** | **2029** | **3.19 MB** | | |

## Batches

| file | batch | first index | last index | commit |
|------|-------|-------------|------------|--------|

## Note

`translation-bg/` is working material and **must not be part of the upstream PR**. That PR
contains only `packages/5e-database/src/2024/bg/`. Before opening it, branch from `main` and bring
over only `src/2024/bg/` (e.g. `git checkout translation/bg -- packages/5e-database/src/2024/bg`),
or drop `translation-bg/` from the PR branch.
