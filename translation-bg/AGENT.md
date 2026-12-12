# Translating one file into Bulgarian

Working rules for anyone (human or agent) translating the 2024 SRD data into Bulgarian.
Paths are relative to `packages/5e-database/`.

## Scope

- **Source:** always `src/2024/en/5e-SRD-<Collection>.json`.
- **Output:** `src/2024/bg/5e-SRD-<Collection>.json` (same file name as the English source).
- **Never edit** `src/2024/en/`, `src/2024/ru/`, `src/2024/pt-BR/` or anything else outside
  `src/2024/bg/` and `translation-bg/`.
- `translation-bg/` is working material. It is not part of the upstream PR.

## Output format: a lean overlay

Upstream rules: `packages/5e-database/CONTRIBUTING.md`, section "Contributing translations".

- The file is a JSON array. Each entry has `index` (copied unchanged from English) plus **only the
  text fields that are translated**.
- **Leave out:** `url`, numbers, booleans, and API reference objects (`{ "index", "name", "url" }`),
  including top-level fields that hold only references or arrays of references
  (e.g. `skills` on Ability-Scores, `school` and `classes` on Spells, `equipment` on
  Equipment-Categories). `ru/` translates the `name` inside such references; we do not.
- **Never add a field** the English record lacks. CI rejects it.
- **Keep the record order** of the English file. No duplicate `index` values.
- Partial files are fine: a record or field that is missing falls back to English.
- Format: 2-space indentation, UTF-8, no BOM, a newline at the end.

### Merge is shallow: nested fields are replaced whole

Both the test suite (`src/tests/translationTestUtils.ts`) and the API (`apps/api/src/util/translation.ts`)
merge with `{ ...english, ...translation }`. A top-level field in the overlay **replaces** the
English field completely; nothing inside it is merged.

So, for a top-level field that mixes text with numbers or references (Monster `actions`,
`special_abilities`, `speed`, `senses`; Subclass `features`; Class `spellcasting`; Equipment `cost`,
`damage`; Species `size_options`; Feat `prerequisites` …):

- Either leave the whole field out, **or** copy the whole value from English and translate only
  the human-readable strings inside it.
- Inside a copied value, keep every number, boolean, `index`, `url` and reference object
  exactly as in English. Do not drop array items or keys.

Example (Monster `aboleth`, `actions[0]`; only `name` and `desc` change):

```json
{
  "name": "Мултиатака",
  "desc": "…",
  "multiattack_type": "actions",
  "actions": [{ "action_name": "Tentacle", "count": "2", "type": "melee" }],
  "action_options": { "choose": 1, "type": "action", "from": { "…": "copied unchanged" } }
}
```

`action_name` points to another action by its English name, and `count` / `type` are codes, so
they stay as in English (note `count` is a string there; keep it a string). When unsure whether a nested string is a code, leave it in English and note it in
`PROGRESS.md`.

### Strings that are not text: never translate

- Paths and URLs: `image`, Classes `class_levels`, Classes `spells`.
- Dice-only strings: Monsters `hit_dice`, `hit_points_roll`, damage dice values.
- Codes and enum-like values: Spells `components` (`V`, `S`, `M`), `attack_type`
  (`melee`/`ranged`), `area_of_effect.type`, `dc.dc_success` (`half`/`none`/`other`),
  Monster `multiattack_type`, `action_name`, `option_type`, `option_set_type`, action `type`,
  `count`, `success_type`, `damage_dice`, `damage_at_slot_level` / `damage_at_character_level` keys.
- Enum-like label fields (Proficiencies `type`, Feats `type`, Poisons `type`, Monsters `size`/`type`,
  Magic-Items `rarity.name`): **OPEN**, see GLOSSARY.md → Decisions. Leave in English until decided.

### Which fields are text

`ru/` may be consulted to see which fields carry text. **Always translate from English, never from
Russian.**

## Language and style

- Use `GLOSSARY.md` terms **exactly**, including capitalisation. When a new recurring term appears
  (it will appear again in other records or files), add it to `GLOSSARY.md` under **Proposed**
  with the English, your BG suggestion and the `index` where you met it. Do not invent variants.
- Respect the decisions in `GLOSSARY.md`. Until an OPEN decision is closed, use the first
  (proposed) option and add the file to the note column in `PROGRESS.md` so it can be revised.
- **Keep formatting:** `\n`, Markdown (`**bold**`, `*italic*`, tables with the same number of
  columns and the `|---|` row), lists, and line structure. Same number of lines and table rows as
  English, same number of items in string arrays (`desc`, `notes`, `components`).
- **Dice keep the Latin "d":** `1d6`, `2d8 + 3`, `d20`. Never Cyrillic `д` or `к`.
- Numbers, signs and spacing stay as in English (`+5`, `DC 15` → term from the glossary + `15`).
- Keep the meaning; do not add, summarise or "fix" rules text.

## Batches (big files)

Monsters, Spells, Magic-Items, Features, Equipment, Levels and Classes are done in batches of
records, chosen by `index` in English file order (e.g. Spells `acid-arrow` … `chill-touch`).

- Append each batch to the same `src/2024/bg/` file, keeping English order.
- One commit per batch. Record the range of the last finished batch in `PROGRESS.md`.

## After each file or batch

Run from the repo root (PowerShell):

```powershell
corepack pnpm --filter 5e-database test
```

Must pass.

```powershell
Select-String -Path packages\5e-database\src\2024\bg\*.json -Pattern '\d+[дк]\d+'
```

Must find nothing (Select-String is case-insensitive, so it also catches `Д`/`К`).

Then:

1. Update `translation-bg/PROGRESS.md` (status, batch range, notes).
2. Add any new terms to `GLOSSARY.md` → Proposed.
3. Commit only `src/2024/bg/` and `translation-bg/` with a conventional message, e.g.
   - `feat(db): translate Conditions to Bulgarian`
   - `feat(db): translate Spells to Bulgarian (a–c)`
4. Do not push unless asked.
