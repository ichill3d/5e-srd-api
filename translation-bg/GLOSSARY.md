# Bulgarian glossary (D&D 5e SRD 2024)

Agreed terms and decisions for `src/2024/bg/`. Translators use the **BG** column exactly.
Status values: `agreed` (use it), `proposed` (use it until changed; may be revised), `OPEN`
(a choice is still to be made; use the BG column for now and note the file in PROGRESS.md).

## Decisions

### Agreed

| # | Topic | Decision |
|---|-------|----------|
| A1 | Dice notation | Keep the Latin "d": `1d6`, `2d8 + 3`, `d20`. Never Cyrillic `д` or `к`. |

### OPEN

| # | Topic | Options | Notes |
|---|-------|---------|-------|
| O1 | **OPEN:** units of distance | keep feet (`30 фута`) **or** convert to metres (`9 м`) | `ru/` kept feet. Affects Spells `range` and `description`, Monsters `speed`, `senses`, `languages`, every "ft." in text. Converting changes numbers inside text, which the rules key on (5-ft. grid). |
| O2 | **OPEN:** translate proper names? | translate **or** keep English (or transliterate) for class, species, spell and magic item names | Affects `name` in Classes, Subclasses, Species, Subspecies, Spells, Magic-Items, and every mention of them in text. |
| O3 | **OPEN:** addressing the reader | `ти` **or** `Вие` | English rules text says "you" throughout (Conditions, Feats, Features, Spells). |
| O4 | **OPEN:** Dexterity | **Ловкост** (ЛОВ) **or** Сръчност (СРЪ) | If Ловкост, "Sleight of Hand" must not be "Ловкост на ръцете" (see Skills). |
| O5 | **OPEN:** Constitution | **Издръжливост** (ИЗД) **or** Телосложение (ТЕЛ) | |
| O6 | **OPEN:** weapon mastery Nick | **Резка** **or** Бърз удар | |
| O7 | **OPEN:** weapon mastery Vex | **Тормоз** **or** Притискане | |
| O8 | **OPEN:** enum-like label fields | translate **or** keep English | Proficiencies `type` (`Skills`, `Saving Throws` …), Feats `type` (`origin`, `general` …), Poisons `type` (`contact`, `ingested` …), Monsters `size` / `type`, Magic-Items `rarity.name`. Clients may filter on these values. Until decided, leave them in English. |

## Terms

### Ability scores (`5e-SRD-Ability-Scores.json`; fields `full_name` / `name`)

| index | EN | BG | alternative | status |
|-------|----|----|-------------|--------|
| str | Strength (STR) | Сила (СИЛ) | | proposed |
| dex | Dexterity (DEX) | Ловкост (ЛОВ) | Сръчност (СРЪ) | OPEN (O4) |
| con | Constitution (CON) | Издръжливост (ИЗД) | Телосложение (ТЕЛ) | OPEN (O5) |
| int | Intelligence (INT) | Интелект (ИНТ) | | proposed |
| wis | Wisdom (WIS) | Мъдрост (МЪД) | | proposed |
| cha | Charisma (CHA) | Харизма (ХАР) | | proposed |

### Skills (`5e-SRD-Skills.json`)

| index | EN | BG | alternative | status |
|-------|----|----|-------------|--------|
| acrobatics | Acrobatics | Акробатика | | proposed |
| animal-handling | Animal Handling | Боравене с животни | | proposed |
| arcana | Arcana | Тайнознание | | proposed |
| athletics | Athletics | Атлетика | | proposed |
| deception | Deception | Измама | | proposed |
| history | History | История | | proposed |
| insight | Insight | Проницателност | | proposed |
| intimidation | Intimidation | Сплашване | | proposed |
| investigation | Investigation | Разследване | | proposed |
| medicine | Medicine | Медицина | | proposed |
| nature | Nature | Природа | | proposed |
| perception | Perception | Възприятие | | proposed |
| performance | Performance | Артистичност | Изпълнение | proposed |
| persuasion | Persuasion | Убеждаване | | proposed |
| religion | Religion | Религия | | proposed |
| sleight-of-hand | Sleight of Hand | Бързи ръце | | proposed (avoids clashing with Ловкост) |
| stealth | Stealth | Промъкване | Прикриване | proposed |
| survival | Survival | Оцеляване | | proposed |

### Conditions (`5e-SRD-Conditions.json`)

Labels are masculine; in running text the participle agrees with the noun it describes
(e.g. "съществото е Уплашено", "целта е Повалена").

| index | EN | BG | alternative | status |
|-------|----|----|-------------|--------|
| blinded | Blinded | Ослепен | | proposed |
| charmed | Charmed | Омаян | Очарован | proposed |
| deafened | Deafened | Оглушен | | proposed |
| exhaustion | Exhaustion | Изтощение | | proposed |
| frightened | Frightened | Уплашен | | proposed |
| grappled | Grappled | Сграбчен | | proposed |
| incapacitated | Incapacitated | Обезвреден | | proposed |
| invisible | Invisible | Невидим | | proposed |
| paralyzed | Paralyzed | Парализиран | | proposed |
| petrified | Petrified | Вкаменен | | proposed |
| poisoned | Poisoned | Отровен | | proposed |
| prone | Prone | Повален | | proposed |
| restrained | Restrained | Обездвижен | | proposed |
| stunned | Stunned | Зашеметен | | proposed |
| unconscious | Unconscious | В безсъзнание | | proposed |

### Damage types (`5e-SRD-Damage-Types.json`)

`name` is the plural adjective; in text use "X щети" (e.g. "2d6 Огнени щети", lowercase or
capitalised to match the English capitalisation of the damage type).

| index | EN | BG | alternative | status |
|-------|----|----|-------------|--------|
| acid | Acid | Киселинни | | proposed |
| bludgeoning | Bludgeoning | Ударни | | proposed |
| cold | Cold | Ледени | | proposed |
| fire | Fire | Огнени | | proposed |
| force | Force | Силови | | proposed |
| lightning | Lightning | Електрически | | proposed |
| necrotic | Necrotic | Некротични | | proposed |
| piercing | Piercing | Пробождащи | | proposed |
| poison | Poison | Отровни | | proposed |
| psychic | Psychic | Психически | | proposed |
| radiant | Radiant | Сияйни | | proposed |
| slashing | Slashing | Режещи | | proposed |
| thunder | Thunder | Гръмови | | proposed |

### Magic schools (`5e-SRD-Magic-Schools.json`)

| index | EN | BG | alternative | status |
|-------|----|----|-------------|--------|
| abjuration | Abjuration | Ограждане | | proposed |
| conjuration | Conjuration | Призоваване | | proposed |
| divination | Divination | Прорицание | | proposed |
| enchantment | Enchantment | Омагьосване | | proposed |
| evocation | Evocation | Въплъщение | | proposed |
| illusion | Illusion | Илюзия | | proposed |
| necromancy | Necromancy | Некромантия | | proposed |
| transmutation | Transmutation | Преобразуване | | proposed |

### Weapon mastery properties (`5e-SRD-Weapon-Mastery-Properties.json`)

| index | EN | BG | alternative | status |
|-------|----|----|-------------|--------|
| cleave | Cleave | Разсичане | | proposed |
| graze | Graze | Одраскване | | proposed |
| nick | Nick | Резка | Бърз удар | OPEN (O6) |
| push | Push | Изтласкване | | proposed |
| sap | Sap | Отслабване | | proposed |
| slow | Slow | Забавяне | | proposed |
| topple | Topple | Събаряне | | proposed |
| vex | Vex | Тормоз | Притискане | OPEN (O7) |

## Core rules terms

To be filled in. Status is `todo` until a BG term is chosen.

### Rolls and checks

| EN | BG | alternative | status |
|----|----|-------------|--------|
| ability check | | | todo |
| saving throw | | | todo |
| attack roll | | | todo |
| Difficulty Class (DC) | | | todo |
| Advantage | | | todo |
| Disadvantage | | | todo |
| Critical Hit | | | todo |
| Proficiency Bonus | | | todo |
| proficiency | | | todo |
| Expertise | | | todo |
| Heroic Inspiration | | | todo |

### Defence and health

| EN | BG | alternative | status |
|----|----|-------------|--------|
| Armor Class (AC) | | | todo |
| Hit Points (HP) | | | todo |
| Temporary Hit Points | | | todo |
| Hit Point Dice | | | todo |
| Bloodied | | | todo |
| Resistance | | | todo |
| Vulnerability | | | todo |
| Immunity | | | todo |

### Actions and time

| EN | BG | alternative | status |
|----|----|-------------|--------|
| action | | | todo |
| Bonus Action | | | todo |
| Reaction | | | todo |
| turn | | | todo |
| round | | | todo |
| Initiative | | | todo |
| Opportunity Attack | | | todo |
| Short Rest | | | todo |
| Long Rest | | | todo |
| Difficult Terrain | | | todo |
| Cover (Half / Three-Quarters / Total) | | | todo |

### Creatures

| EN | BG | alternative | status |
|----|----|-------------|--------|
| creature type | | | todo |
| Aberration | | | todo |
| Beast | | | todo |
| Celestial | | | todo |
| Construct | | | todo |
| Dragon | | | todo |
| Elemental | | | todo |
| Fey | | | todo |
| Fiend | | | todo |
| Giant | | | todo |
| Humanoid | | | todo |
| Monstrosity | | | todo |
| Ooze | | | todo |
| Plant | | | todo |
| Undead | | | todo |
| Swarm of Tiny … | | | todo |
| size | | | todo |
| Tiny | | | todo |
| Small | | | todo |
| Medium | | | todo |
| Large | | | todo |
| Huge | | | todo |
| Gargantuan | | | todo |
| Speed | | | todo |
| Walk / Burrow / Climb / Fly / Swim / Hover | | | todo |
| senses | | | todo |
| Blindsight | | | todo |
| Darkvision | | | todo |
| Tremorsense | | | todo |
| Truesight | | | todo |
| Passive Perception | | | todo |
| Multiattack | | | todo |
| Legendary Actions | | | todo |
| Legendary Resistance | | | todo |
| Challenge Rating (CR) | | | todo |

### Spells

| EN | BG | alternative | status |
|----|----|-------------|--------|
| cantrip | | | todo |
| spell slot | | | todo |
| casting time | | | todo |
| range | | | todo |
| Self / Touch | | | todo |
| components (Verbal, Somatic, Material) | | | todo |
| duration | | | todo |
| Instantaneous | | | todo |
| Concentration | | | todo |
| Ritual | | | todo |
| spell save DC | | | todo |
| spell attack | | | todo |
| area of effect | | | todo |
| Cone | | | todo |
| Cube | | | todo |
| Cylinder | | | todo |
| Emanation | | | todo |
| Line | | | todo |
| Sphere | | | todo |

### 2024 stat-block phrases

Counts are occurrences in `en/5e-SRD-Monsters.json`.

| EN | BG | alternative | status |
|----|----|-------------|--------|
| Melee Attack Roll: (367) | | | todo |
| Ranged Attack Roll: (50) | | | todo |
| Hit: (440) | | | todo |
| Miss: | | | todo |
| Hit or Miss: (4) | | | todo |
| Failure: (196) | | | todo |
| Success: (102) | | | todo |
| Failure or Success: (24) | | | todo |
| First Failure: (9) / Second Failure: (12) | | | todo |
| Trigger: (20) | | | todo |
| Response: (19) | | | todo |
| reach 5 ft. / range 80/320 ft. | | | todo (depends on O1) |

## Proposed

New recurring terms found while translating. Format: `EN | BG suggestion | index/file where met | note`.

| EN | BG | where | note |
|----|----|-------|------|
