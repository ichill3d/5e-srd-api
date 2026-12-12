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

Proposals, status `proposed` until agreed. Labels in Title Case in English stay capitalised in
Bulgarian (e.g. "Предимство", "Бонус действие"); generic words stay lowercase.

### Rolls and checks

| EN | BG | alternative | status |
|----|----|-------------|--------|
| ability check | проверка на характеристика | | proposed |
| saving throw | спасително хвърляне | спасяване | proposed (`Saving Throws` → Спасителни хвърляния) |
| attack roll | хвърляне за атака | атакуващо хвърляне | proposed |
| Difficulty Class (DC) | Клас на трудност (КТ) | Степен на трудност (СТ) | proposed ("DC 15" → "КТ 15") |
| Advantage | Предимство | | proposed |
| Disadvantage | Неизгода | Недостатък | proposed |
| Critical Hit | Критичен удар | | proposed |
| Proficiency Bonus | Бонус за владеене | Бонус за умелост | proposed |
| proficiency | владеене | умелост | proposed ("you have proficiency in X" → "владееш X") |
| Expertise | Експертност | Вещина | proposed (not "Майсторство": that is close to weapon mastery) |
| Heroic Inspiration | Героично вдъхновение | | proposed |

### Defence and health

| EN | BG | alternative | status |
|----|----|-------------|--------|
| Armor Class (AC) | Клас на защита (КЗ) | Клас на бронята (КБ) | proposed |
| Hit Points (HP) | Точки живот (ТЖ) | Жизнени точки | proposed |
| Temporary Hit Points | Временни точки живот | | proposed |
| Hit Point Dice | Зарове за живот | Зарове за точки живот | proposed |
| Bloodied | Окървавен | Ранен | proposed (agrees with the noun, like conditions) |
| Resistance | Устойчивост | | proposed |
| Vulnerability | Уязвимост | | proposed |
| Immunity | Имунитет | | proposed |

### Actions and time

| EN | BG | alternative | status |
|----|----|-------------|--------|
| action | действие | | proposed |
| Bonus Action | Бонус действие | Допълнително действие | proposed |
| Reaction | Реакция | | proposed |
| turn | ход | | proposed |
| round | рунд | кръг | proposed |
| Initiative | Инициатива | | proposed |
| Opportunity Attack | Атака при възможност | | proposed |
| Short Rest | Кратка почивка | | proposed |
| Long Rest | Дълга почивка | | proposed |
| Difficult Terrain | Труден терен | | proposed |
| Cover (Half / Three-Quarters / Total) | Прикритие (Половин / Три четвърти / Пълно) | | proposed (if kept, Stealth should be Промъкване, not Прикриване) |

### Creatures

Size labels are masculine, like conditions; in text they agree with the noun
("Голямо или по-малко същество").

| EN | BG | alternative | status |
|----|----|-------------|--------|
| creature type | вид същество | тип същество | proposed |
| Aberration | Аберация | | proposed |
| Beast | Звяр | | proposed |
| Celestial | Небожител | | proposed |
| Construct | Конструкт | | proposed |
| Dragon | Дракон | | proposed |
| Elemental | Елементал | Стихиал | proposed |
| Fey | Фея | Вълшебно същество | proposed |
| Fiend | Изчадие | | proposed (not "Демон": Demon is a separate monster group) |
| Giant | Великан | Гигант | proposed |
| Humanoid | Хуманоид | | proposed |
| Monstrosity | Изрод | Чудовище | proposed (keeps "чудовище" free for generic "monster") |
| Ooze | Слуз | Желе | proposed |
| Plant | Растение | | proposed |
| Undead | Немъртъв | | proposed |
| Swarm of Tiny … | Рояк от Мънички … | | proposed |
| size | размер | | proposed |
| Tiny | Мъничък | Миниатюрен | proposed |
| Small | Малък | | proposed |
| Medium | Среден | | proposed |
| Large | Голям | | proposed |
| Huge | Огромен | | proposed |
| Gargantuan | Исполински | Гигантски | proposed |
| Speed | Скорост | | proposed |
| Walk / Burrow / Climb / Fly / Swim / Hover | Ходене / Ровене / Катерене / Летене / Плуване / Реене | Копаене (Burrow), Зависване (Hover) | proposed |
| senses | сетива | | proposed |
| Blindsight | Сляпо зрение | Слепоусещане | proposed |
| Darkvision | Тъмновиждане | Нощно зрение | proposed |
| Tremorsense | Вибрационно усещане | Трусоусещане | proposed |
| Truesight | Истинско зрение | | proposed |
| Passive Perception | Пасивно възприятие | | proposed |
| Multiattack | Мултиатака | Множествена атака | proposed |
| Legendary Actions | Легендарни действия | | proposed |
| Legendary Resistance | Легендарна устойчивост | | proposed |
| Challenge Rating (CR) | Степен на опасност (СО) | Ниво на предизвикателство (НП) | proposed |

### Spells

| EN | BG | alternative | status |
|----|----|-------------|--------|
| cast (a spell) | изричам (заклинание) | правя (заклинание) | proposed |
| cantrip | магийка | малко заклинание | proposed |
| spell slot | клетка за заклинание | слот за заклинание | proposed |
| casting time | време за изричане | | proposed |
| range | обхват | | proposed |
| Self / Touch | Себе си / Допир | | proposed |
| components (Verbal, Somatic, Material) | компоненти (Словесен, Жестов, Материален) | | proposed (the `V`/`S`/`M` codes stay English) |
| duration | продължителност | | proposed |
| Instantaneous | Мигновено | | proposed |
| Concentration | Концентрация | | proposed |
| Ritual | Ритуал | | proposed |
| spell save DC | КТ за спасяване от заклинанията | | proposed |
| spell attack | атака със заклинание | заклинателна атака | proposed |
| area of effect | зона на действие | област на въздействие | proposed |
| Cone | Конус | | proposed |
| Cube | Куб | | proposed |
| Cylinder | Цилиндър | | proposed |
| Emanation | Излъчване | Еманация | proposed |
| Line | Линия | | proposed |
| Sphere | Сфера | | proposed |

### 2024 stat-block phrases

Counts are occurrences in `en/5e-SRD-Monsters.json`.

| EN | BG | alternative | status |
|----|----|-------------|--------|
| Melee Attack Roll: (367) | Хвърляне за атака в близък бой: | Хвърляне за атака отблизо: | proposed |
| Ranged Attack Roll: (50) | Хвърляне за атака от разстояние: | Хвърляне за атака отдалеч: | proposed |
| Hit: (440) | Попадение: | | proposed |
| Miss: | Пропуск: | | proposed |
| Hit or Miss: (4) | Попадение или пропуск: | | proposed |
| Failure: (196) | Провал: | | proposed |
| Success: (102) | Успех: | | proposed |
| Failure or Success: (24) | Провал или успех: | | proposed |
| First Failure: (9) / Second Failure: (12) | Първи провал: / Втори провал: | | proposed |
| Trigger: (20) | Повод: | Условие: | proposed |
| Response: (19) | Отговор: | | proposed (not "Реакция": clashes with Reaction) |
| reach 5 ft. / range 80/320 ft. | досег 5 фута / обхват 80/320 фута | | proposed (units depend on O1) |

## Proposed

New recurring terms found while translating. Format: `EN | BG suggestion | index/file where met | note`.

| EN | BG | where | note |
|----|----|-------|------|
