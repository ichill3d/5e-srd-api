# Translating the SRD into Bulgarian: workflow

How to drive the AI agent through the translation: one file or one batch per session, with a human review before every commit.

Related files in this folder:
- `AGENT.md`: the rules the agent follows for each file.
- `GLOSSARY.md`: agreed terms and decisions.
- `PROGRESS.md`: what is done.

## Once, before starting

1. **Accept the collaborator invite** to the fork (GitHub email or notifications).
2. **Install Git and Node 24** through nvm. Don't keep a separate Node install in `C:\Program Files\nodejs`, because it blocks nvm. Check:
   ```powershell
   node --version
   ```
   It must print `v24.x`.
3. **Clone and switch to the branch:**
   ```powershell
   git clone https://github.com/ichill3d/5e-srd-api.git
   ```
   ```powershell
   cd 5e-srd-api
   ```
   ```powershell
   git switch translation/bg
   ```
4. **Install and check the tests pass.** Run pnpm through `corepack pnpm`, which needs no admin rights:
   ```powershell
   corepack pnpm install
   ```
   ```powershell
   corepack pnpm --filter 5e-database test
   ```
5. **Read `AGENT.md` and `GLOSSARY.md`.** Don't start translating until every **OPEN** decision in `GLOSSARY.md` is settled with the repo owner: "ти" or "Вие", feet or metres, whether proper names are translated, and the ability-score words.

## Every working session

1. **Pull first:**
   ```powershell
   git pull
   ```
2. **Open a new agent chat** in the repo folder. One session = one file or one batch; a short context keeps the agent consistent.
3. **Paste the prompt for the current phase** (below).
4. **Review before committing.**
   - Read `git diff`.
   - Check the glossary terms and the dice (`1d6`, never `1д6` or `1к6`).
   - Read a few descriptions aloud: is it natural Bulgarian?
   - Have the agent fix anything wrong.
5. **Let the agent commit**, then **push** at the end of the session:
   ```powershell
   git push
   ```

## Phase 1: the short-list files (one file per session)

Ability-Scores, Skills, Conditions, Damage-Types, Magic-Schools, Weapon-Mastery-Properties, Weapon-Properties, Alignments, Languages, Equipment-Categories.

```text
Read translation-bg/AGENT.md and translation-bg/GLOSSARY.md.
Translate src/2024/en/5e-SRD-Conditions.json to src/2024/bg/ following AGENT.md.
Use the agreed glossary terms; put any new recurring term under "Proposed" in GLOSSARY.md.
Run the tests and the dice check, update PROGRESS.md, show me the diff, and wait for my OK before committing.
```

After each file: **move the terms you approved from "proposed" to "agreed" in `GLOSSARY.md`.** Phase 1 builds the glossary everything else depends on.

## Phase 2: medium files (one file per session)

Species, Subspecies, Backgrounds, Feats, Proficiencies, Traits, Poisons, Equipment.

Use the Phase 1 prompt with the file name changed. Start filling the "Core rules terms" in the glossary here; this is where they first come up in quantity.

## Phase 3: big files (batches)

Classes, Subclasses, Features, Levels, Magic-Items, Spells, Monsters.

Batch size is about **30 KB of English per session**: roughly 20 spells, 25 magic items, 30 features or 8 monsters. The same prompt works for every batch:

```text
Read translation-bg/AGENT.md and translation-bg/GLOSSARY.md.
For src/2024/en/5e-SRD-Spells.json, find the records not yet in src/2024/bg/5e-SRD-Spells.json
and translate the next 20 in English file order, appending them to the bg file.
Run the tests and the dice check, update PROGRESS.md (e.g. "60/339"), show me the diff, and wait for my OK before committing.
```

**Review the first batch of each big file especially carefully.** It sets the patterns for the rest, e.g. how stat-block lines like "Melee Attack Roll:" and "Hit:" are phrased.

## After each phase: a consistency pass (its own session)

```text
Read translation-bg/GLOSSARY.md. Check every file in src/2024/bg/ for terms that contradict the agreed glossary,
the same English term translated two ways, leftover English sentences, and dice written with "д" or "к".
List the problems by file and index; fix nothing until I confirm.
```

## Rules of thumb

- **The agent never decides terminology on its own.** It proposes in `GLOSSARY.md`; a human approves.
- **One commit per file or batch.** A bad batch can then be undone with `git revert` without losing other work.
- **Tests passing isn't the same as a good translation.** The tests catch structure problems (unknown `index`, extra fields); only the human review catches bad Bulgarian.
- **Push at least daily**, so progress is visible on GitHub.
- **Only touch `src/2024/bg/` and `translation-bg/`.** Never edit `en/`, `ru/` or anything else.
