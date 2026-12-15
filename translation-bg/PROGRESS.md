# Translation progress (2024 → bg)

Source: `packages/5e-database/src/2024/en/`. Output: `packages/5e-database/src/2024/bg/`.
Records and size are of the English file. Status: `todo` → `in progress` → `done` (tests pass) → `reviewed`.
Big files are done in batches; put the last finished `index` range in notes.

| # | file | records | size | status | notes |
|---|------|--------:|-----:|--------|-------|
| 1 | `5e-SRD-Ability-Scores.json` | 6 | 3.4 KB | done |  |
| 2 | `5e-SRD-Skills.json` | 18 | 5.5 KB | done |  |
| 3 | `5e-SRD-Conditions.json` | 15 | 8.0 KB | done | English `petrified` repeats 3 lines and `unconscious` has a stray `**`; mirrored as in English |
| 4 | `5e-SRD-Damage-Types.json` | 13 | 1.9 KB | done |  |
| 5 | `5e-SRD-Magic-Schools.json` | 8 | 1.3 KB | done |  |
| 6 | `5e-SRD-Weapon-Mastery-Properties.json` | 8 | 2.8 KB | done | `nick`, `vex` names use the O6/O7 first option; revise when decided |
| 7 | `5e-SRD-Weapon-Properties.json` | 10 | 3.8 KB | done |  |
| 8 | `5e-SRD-Alignments.json` | 10 | 3.6 KB | done | `abbreviation` translated too (ЗД, НД, … БМ), like ability-score `name` |
| 9 | `5e-SRD-Languages.json` | 19 | 2.9 KB | done | empty `note` left out |
| 10 | `5e-SRD-Equipment-Categories.json` | 30 | 82.2 KB | done | only `name` |
| 11 | `5e-SRD-Species.json` | 9 | 9.7 KB | done | only `name` and `size_options.desc` are text; `type`/`size` left in English (O8) |
| 12 | `5e-SRD-Subspecies.json` | 24 | 16.6 KB | done | only `name`; `traits` are references |
| 13 | `5e-SRD-Backgrounds.json` | 4 | 15.8 KB | done | `name`, `equipment_options[].desc`, `proficiency_choices[].desc`; `feat.note` and item `note` sit inside references, left in English |
| 14 | `5e-SRD-Feats.json` | 17 | 9.7 KB | done | `type` and `prerequisites.feature_named` left in English (O8 / code) |
| 15 | `5e-SRD-Proficiencies.json` | 74 | 34.5 KB | done | only `name`; prefixes "Skill:"/"Tool:"/"Saving Throw:" → "Умение:"/"Инструмент:"/"Спасително хвърляне:", reusing bg Skills and ability abbreviations; `type` left in English (O8) |
| 16 | `5e-SRD-Traits.json` | 68 | 54.9 KB | done | `name`, `description`, `proficiency_choices.desc`; `spells[].uses`/`recovery` ("Proficiency Bonus", "Long Rest") left in English as enum-like (O8); line counts and all numbers match English |
| 17 | `5e-SRD-Poisons.json` | 14 | 6.1 KB | done | `type` left in English (O8) |
| 18 | `5e-SRD-Equipment.json` | 182 | 195.4 KB | done | `name`, `description`, `utilize[].name` (whole `utilize` copied), `don_time`/`doff_time`, `notes`; references (`craft`, `contents`, `storage`, `properties`, `mastery`…) and `cost`/`damage` left out. English quirks mirrored: `bottle-glass` "11/2 pints" (= 1½), `ladder` stray "Lamp (5 SP)", `lamp` and `oil` missing final period, utilize names with leading ": " or space and lowercase "sew" |
| 19 | `5e-SRD-Classes.json` | 12 | 190.6 KB | done | all 12; English quirks mirrored: druid `(a) … or (a) 50 GP`, wizard "two level four spells" (Features say four level 1 spells) |
| 20 | `5e-SRD-Subclasses.json` | 12 | 32.6 KB | done | all 12 |
| 21 | `5e-SRD-Features.json` | 232 | 184.5 KB | done | all 232 |
| 22 | `5e-SRD-Levels.json` | 287 | 194.9 KB | done | all 287; only `name` is text |
| 23 | `5e-SRD-Magic-Items.json` | 277 | 323.2 KB | done | all 277: `name`, `limited-to`, `desc` (whole array, `desc[0]` = item-type line; 7 text batches); `rarity` left in English (O8), `equipment_category`/`variants` are references and left out. English quirks mirrored: `ammunition-1` text says "a bonus" without +1; `ring-of-spell-storing` "1d6 1 levels" (missing operator) kept as is. Square areas written "N на N" (number check flags `bag-of-beans`, `bag-of-holding`, `oil-of-slipperiness` on purpose) |
| 24 | `5e-SRD-Spells.json` | 339 | 528.1 KB | done | all 339: `name`, `casting_time`, `range`, `duration`, `description`, `higher_level`, `material` (9 text batches); `heal_at_slot_level` ("+ MOD"), `components`, `attack_type`, `dc`, `area_of_effect` left out as codes. English quirks mirrored: "the spells ends" (animal-friendship), "ends it turn", "Monsters." with period, "Fiendwhich" (find-steed), "On failed save", leading spaces, `animate-objects` stat block crammed into `higher_level` (same for `giant-insect`, `summon-dragon`), `telekinesis` description cut off mid-sentence ("such as manipulating a simple tool,"), `spiritual-weapon` "every slot level", hyphens used as dashes, `teleport`/`reincarnate` tables flattened into text. Not mirrored: `wall-of-stone` typo "10-footby-20-foot" (written normally). Square areas ("N-foot square", "1 mile square") rendered "N на N", so the number check flags `control-water`, `elementalism`, `freezing-sphere`, `mirage-arcane`, `move-earth` on purpose |
| 25 | `5e-SRD-Monsters.json` | 341 | 1.33 MB | todo | batches; largest file; nested `actions` etc. must be copied whole (see AGENT.md) |
| | **total** | **2029** | **3.19 MB** | | |

## Batches

| file | batch | first index | last index | commit |
|------|-------|-------------|------------|--------|
| Classes | Fighter | `fighter` | `fighter` | |
| Subclasses | Fighter | `champion` | `champion` | |
| Features | Fighter | `fighter-fighting-style` | `champion-survivor` | not contiguous: only Fighter and Champion records |
| Levels | Fighter | `fighter-1` | `champion-18` | not contiguous: only Fighter and Champion records |
| Classes, Subclasses, Features, Levels | other 11 classes | `barbarian` | `evoker-overchannel` | completes all four files |
| Spells | names + short fields | `acid-arrow` | `zone-of-truth` | `name`, `casting_time`, `range`, `duration` only |
| Spells | text 1 | `acid-arrow` | `charm-monster` | 40 spells, ~27 KB |
| Spells | text 2 | `charm-person` | `detect-thoughts` | 44 spells, ~30 KB |
| Spells | text 3 | `dimension-door` | `fire-shield` | 41 spells, ~29 KB |
| Spells | text 4 | `fire-storm` | `heroism` | 40 spells, ~29 KB; also changed "обсег" → "досег" (reach) in earlier Spells and Equipment text to match Weapon-Properties |
| Spells | text 5 | `hex` | `meteor-swarm` | 47 spells, ~29 KB |
| Spells | text 6 | `mind-blank` | `protection-from-evil-and-good` | 35 spells, ~30 KB |
| Spells | text 7 | `protection-from-poison` | `suggestion` | 53 spells, ~29 KB |
| Spells | text 8 | `summon-dragon` | `water-breathing` | 31 spells, ~29 KB |
| Spells | text 9 | `water-walk` | `zone-of-truth` | 8 spells, ~8 KB |
| Magic-Items | names + limited-to | `adamantine-armor` | `wings-of-flying` | `name`, `limited-to` only |
| Magic-Items | text 1 | `adamantine-armor` | `crystal-ball-of-telepathy` | 55 items, ~29 KB |
| Magic-Items | text 2 | `crystal-ball-of-true-seeing` | `gauntlets-of-ogre-power` | 34 items, ~29 KB |
| Magic-Items | text 3 | `gem-of-brightness` | `mace-of-disruption` | 35 items, ~29 KB |
| Magic-Items | text 4 | `mace-of-smiting` | `potion-of-longevity` | 42 items, ~29 KB; Avatar of Death stat block |
| Magic-Items | text 5 | `potion-of-mind-reading` | `shield-of-missile-attraction` | 51 items, ~29 KB |
| Magic-Items | text 6 | `shield-of-the-cavalier` | `wand-of-fireballs` | 39 items, ~29 KB |
| Magic-Items | text 7 | `wand-of-lightning-bolts` | `wings-of-flying` | 21 items, ~10 KB |

## Note

`translation-bg/` is working material and **must not be part of the upstream PR**. That PR
contains only `packages/5e-database/src/2024/bg/`. Before opening it, branch from `main` and bring
over only `src/2024/bg/` (e.g. `git checkout translation/bg -- packages/5e-database/src/2024/bg`),
or drop `translation-bg/` from the PR branch.
