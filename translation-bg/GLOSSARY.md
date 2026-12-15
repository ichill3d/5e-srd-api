# Bulgarian glossary (D&D 5e SRD 2024)

Agreed terms and decisions for `src/2024/bg/`. Translators use the **BG** column exactly.
Status values: `agreed` (use it), `proposed` (use it until changed; may be revised), `OPEN`
(a choice is still to be made; use the BG column for now and note the file in PROGRESS.md).

## Decisions

### Agreed

| # | Topic | Decision |
|---|-------|----------|
| A1 | Dice notation | Keep the Latin "d": `1d6`, `2d8 + 3`, `d20`. Never Cyrillic `д` or `к`. |
| A2 | Units of distance (was O1) | Keep feet: `30 фута`, `5 фута`; numbers unchanged. |
| A3 | Proper names (was O2) | Translate: Fighter → Воин, Champion → Шампион; same for species, spells, magic items. |
| A4 | Addressing the reader (was O3) | `ти`: "Получаваш Предимство…", "твоите хвърляния за атака". |
| A5 | Dexterity (was O4) | Ловкост (ЛОВ). Sleight of Hand → Бързи ръце. |
| A6 | Constitution (was O5) | Издръжливост (ИЗД). |

### OPEN

| # | Topic | Options | Notes |
|---|-------|---------|-------|
| O6 | **OPEN:** weapon mastery Nick | **Резка** **or** Бърз удар | |
| O7 | **OPEN:** weapon mastery Vex | **Тормоз** **or** Притискане | |
| O8 | **OPEN:** enum-like label fields | translate **or** keep English | Proficiencies `type` (`Skills`, `Saving Throws` …), Feats `type` (`origin`, `general` …), Poisons `type` (`contact`, `ingested` …), Monsters `size` / `type`, Magic-Items `rarity.name`. Clients may filter on these values. Until decided, leave them in English. |

## Terms

### Ability scores (`5e-SRD-Ability-Scores.json`; fields `full_name` / `name`)

| index | EN | BG | alternative | status |
|-------|----|----|-------------|--------|
| str | Strength (STR) | Сила (СИЛ) | | proposed |
| dex | Dexterity (DEX) | Ловкост (ЛОВ) | | agreed (A5) |
| con | Constitution (CON) | Издръжливост (ИЗД) | | agreed (A6) |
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
| condition | състояние | Conditions | "имаш състоянието Ослепен" |
| D20 Test | Тест с d20 | Conditions `exhaustion` | |
| Exhaustion level | ниво на Изтощение | Conditions `exhaustion` | |
| line of sight | пряка видимост | Conditions `frightened` | |
| within 5 feet of | в рамките на 5 фута от | Conditions, Weapon-Mastery | |
| has Advantage/Disadvantage on X | има Предимство/Неизгода при X | Conditions | "Attack rolls against you have Advantage" → "Хвърлянията за атака срещу теб са с Предимство" |
| ability modifier | модификатор на характеристика | Weapon-Mastery `cleave` | "Strength modifier" → "модификатор за Сила" |
| Strength score | стойност на Сила | Weapon-Properties `heavy` | |
| Attack action / Magic action | действието Атака / действието Магия | Weapon-Mastery `nick`, Features `fighter-action-surge` | |
| Melee weapon / Ranged weapon | Оръжие за близък бой / Оръжие за далечен бой | Weapon-Properties `heavy` | |
| melee attack / ranged attack | атака в близък бой / атака от разстояние | Weapon-Properties | matches the stat-block phrases |
| Simple / Martial weapons | Прости / Бойни оръжия | Features `fighter-weapon-mastery` | |
| Ammunition, Finesse, Heavy, Light, Loading, Range, Reach, Thrown, Two-Handed, Versatile | Боеприпаси, Изящно, Тежко, Леко, Презареждане, Обхват, Досег, Метателно, Двуръчно, Универсално | Weapon-Properties | adjectives agree with "оръжие" (neuter) |
| mastery property | свойство за майсторство | Features `fighter-weapon-mastery` | |
| Unarmed Strike | Невъоръжен удар | Features `champion-improved-critical` | |
| Death Saving Throw | Спасително хвърляне срещу смърт | Features `champion-survivor` | |
| feat | талант | Features `fighter-fighting-style` | "Feats" → „Таланти“ |
| feature (class feature) | способност | Features | "Fighter Features table" → "таблицата Способности на Воина"; changed from умение, which clashed with skill |
| skill | умение | Skills, Features | "skill proficiency" → "умение, което владееш" |
| ability (generic, "gain the ability to") | възможност | Features | avoids clashing with способност (feature) |
| subclass | подклас | Features `fighter-subclass` | |
| Fighter level | ниво на Воин | Features | |
| Fighter / Champion | Воин / Шампион | Classes, Subclasses, Levels | per A3 |
| Fighting Style | Боен стил | Features | Defense (fighting style) → Защита |
| Second Wind | Второ дихание | Features | |
| Weapon Mastery | Майсторство с оръжия | Features | |
| Action Surge | Изблик на действие | Features | |
| Ability Score Improvement | Подобряване на характеристика | Features | recurs in every class |
| Extra Attack | Допълнителна атака | Features | recurs in other classes |
| Epic Boon | Епичен дар | Features | Boon of Combat Prowess → Дар на бойната мощ |
| Shortsword, Dagger | Къс меч, Кинжал | Weapon-Properties `light` | Equipment names, check in Phase 2 |
| Chain Mail, Greatsword, Flail, Javelin, Dungeoneer's Pack, Studded Leather Armor, Scimitar, Longbow, Arrows, Quiver | Ризница, Голям меч, Боен цеп, Мятащо копие, Комплект за подземия, Обкована кожена броня, Ятаган, Дълъг лък, Стрели, Колчан | Classes `fighter` | Equipment names, check in Phase 2 |
| GP (gold pieces) | ЗМ (златни монети) | Classes `fighter` | |
| species | вид | Species `human` | "Choose a size when you select this species" → "Избери размер, когато избираш този вид" |
| Dragonborn, Dwarf, Elf, Gnome, Goliath, Halfling, Human, Orc, Tiefling | Драконороден, Джудже, Елф, Гном, Голиат, Полуръст, Човек, Орк, Тифлинг | Species | per A3; alternatives: Хобит (Halfling) |

### Classes (proposed while translating Classes, Subclasses, Features, Levels)

| EN | BG | note |
|----|----|------|
| Barbarian, Bard, Cleric, Druid, Monk, Paladin, Ranger, Rogue, Sorcerer, Warlock, Wizard | Варварин, Бард, Жрец, Друид, Монах, Паладин, Следотърсач, Мошеник, Чародей, Чернокнижник, Магьосник | per A3 |
| Path of the Berserker, College of Lore, Life Domain, Circle of the Land, Warrior of the Open Hand, Oath of Devotion, Hunter, Thief, Draconic Sorcery, Fiend Patron, Evoker | Път на Берсерка, Колеж на Знанието, Домейн на Живота, Кръг на Земята, Воин на Отворената длан, Клетва за Преданост, Ловец, Крадец, Драконово чародейство, Покровител Изчадие, Въплътител | Levels use the short form: Берсерк, Знание, Живот, Земя, Отворена длан, Преданост |
| Spellcasting (feature) | Заклинателство | |
| Cantrips / Spell Slots / Prepared Spells / Spellcasting Ability / Spellcasting Focus | Магийки / Клетки за заклинания / Подготвени заклинания / Заклинателна характеристика / Заклинателен фокус | |
| spell list / spellbook | списък със заклинания / книга със заклинания | |
| Arcane Focus / Druidic Focus / Holy Symbol | Тайнствен фокус / Друидски фокус / Свещен символ | |
| Channel Divinity | Насочване на божествеността | Cleric, Paladin |
| Divine Strike (Cleric) / Divine Smite (spell) | Божествен удар / Божествено наказание | Smite → наказание everywhere, to keep the two apart |
| Rage / Rage Damage | Ярост / Щети от Ярост | |
| Bardic Inspiration | Бардово вдъхновение | |
| Wild Shape | Див облик | |
| Focus Points / Martial Arts die | Точки фокус / зар за Бойни изкуства | |
| Flurry of Blows / Patient Defense / Step of the Wind | Вихър от удари / Търпелива защита / Стъпка на вятъра | |
| Sneak Attack / Cunning Strike / Cunning Action | Подла атака / Хитър удар / Хитро действие | |
| Sorcery Points / Metamagic / Innate Sorcery | Точки чародейство / Метамагия / Вродена магия | |
| Pact Magic / Eldritch Invocations / Mystic Arcanum | Пактова магия / Зловещи призиви / Мистичен аркан | |
| Lay On Hands / Aura of Protection | Полагане на ръце / Аура на защитата | |
| Dash, Disengage, Dodge, Hide, Utilize, Magic (actions) | Бяг, Оттегляне, Отбягване, Скриване, Използване, Магия | Withdraw (Cunning Strike) → Отстъпление; Evasion → Изплъзване |
| Grapple / Shove | Сграбчване / Блъскане | |
| Bright Light / Dim Light | Ярка светлина / Слаба светлина | |
| Half / Three-Quarters / Total Cover | Половин прикритие / Прикритие три четвърти / Пълно прикритие | |
| Climb / Swim / Fly Speed | Скорост на катерене / на плуване / на летене | |
| Lower Planes / Outer Planes | Долните планове / Външните планове | |
| Game Master (GM) | Водещ на играта (ВИ) | |
| stat block | блок със статистики | |
| pound (weight) | паунд | kept like feet (A2) |
| Rules Glossary / Character Creation / Spells / Monsters / Feats | „Речник на правилата“ / „Създаване на персонаж“ / „Заклинания“ / „Чудовища“ / „Таланти“ | chapter names, in „…“ quotes |
| Boon of Combat Prowess / Irresistible Offense / Spell Recall / Fate / Dimensional Travel / Truesight / the Night Spirit | Дар на бойната мощ / на неудържимото нападение / на заклинателната памет / на съдбата / на пространствените пътувания / на истинското зрение / на нощния дух | Feats |

### Spell names used in class text (apply in Spells)

| EN | BG |
|----|----|
| Acid Splash, Aid, Alter Self, Animal Friendship, Arcane Eye, Aura of Life | Киселинен плясък, Подкрепа, Промяна на себе си, Приятелство с животни, Тайнствено око, Аура на живота |
| Beacon of Hope, Bless, Blight, Blur, Burning Hands, Charm Monster, Charm Person | Фар на надеждата, Благословия, Изсъхване, Размиване, Горящи ръце, Омайване на чудовище, Омайване на личност |
| Chromatic Orb, Color Spray, Command, Commune, Cone of Cold, Contact Other Plane, Cure Wounds | Хроматично кълбо, Цветна вълна, Заповед, Общение, Конус от студ, Връзка с друг план, Лекуване на рани |
| Dancing Lights, Death Ward, Detect Magic, Dispel Magic, Dissonant Whispers, Divine Smite, Dragon's Breath, Druidcraft | Танцуващи светлини, Защита от смърт, Откриване на магия, Разсейване на магия, Нестройни шепоти, Божествено наказание, Драконов дъх, Друидство |
| Eldritch Blast, Ensnaring Strike, Faerie Fire, Fear, Feather Fall, Find Familiar, Find Steed, Fire Bolt, Fire Shield, Fireball | Зловещ взрив, Оплитащ удар, Вълшебен огън, Страх, Перено падане, Намиране на фамилиар, Намиране на ездитно животно, Огнена стрела, Огнен щит, Огнено кълбо |
| Flame Strike, Fly, Fog Cloud, Freedom of Movement, Geas, Greater Restoration, Guardian of Faith, Guidance, Guiding Bolt | Огнен стълб, Летене, Облак мъгла, Свобода на движението, Зарок, Голямо възстановяване, Пазител на вярата, Напътствие, Насочващ лъч |
| Hallow, Healing Word, Heroism, Hex, Hold Person, Hunter's Mark, Ice Storm, Identify, Insect Plague | Освещаване, Лечебно слово, Героизъм, Проклятие, Сковаване на личност, Белег на ловеца, Ледена буря, Разпознаване, Нашествие на насекоми |
| Legend Lore, Lesser Restoration, Light, Lightning Bolt, Mage Armor, Mage Hand, Magic Missile, Mass Cure Wounds, Mass Healing Word, Misty Step | Знание за легендите, Малко възстановяване, Светлина, Мълния, Магическа броня, Магическа ръка, Магически снаряд, Масово лекуване на рани, Масово лечебно слово, Мъглива стъпка |
| Polymorph, Power Word Heal, Power Word Kill, Prestidigitation, Produce Flame, Protection from Evil and Good | Превъплъщение, Слово на силата: Изцеление, Слово на силата: Смърт, Фокусничество, Създаване на пламък, Защита от зло и добро |
| Ray of Frost, Ray of Sickness, Revivify, Sacred Flame, Scorching Ray, Searing Smite, Shield of Faith, Shocking Grasp, Sleep, Sleet Storm | Лъч на скреж, Лъч на болестта, Съживяване, Свещен пламък, Изгарящ лъч, Изгарящо наказание, Щит на вярата, Шокова хватка, Сън, Суграшична буря |
| Sorcerous Burst, Speak with Animals, Starry Wisp, Stinking Cloud, Suggestion, Summon Dragon, Thaumaturgy, Thunderwave, Tree Stride | Чародейски изблик, Говор с животни, Звездна искрица, Вонящ облак, Внушение, Призоваване на дракон, Тауматургия, Гръмовна вълна, Ход през дървета |
| Vicious Mockery, Wall of Fire, Wall of Stone, Web, Wish, Zone of Truth | Злобна подигравка, Огнена стена, Каменна стена, Паяжина, Желание, Зона на истината |

### Equipment names used in class text (check in Equipment)

| EN | BG |
|----|----|
| Greataxe, Handaxe, Mace, Sickle, Quarterstaff, Spear, Longsword, Halberd, Shortbow | Голяма брадва, Ръчна брадва, Боздуган, Сърп, Тояга, Копие, Дълъг меч, Алебарда, Къс лък |
| Leather Armor, Chain Shirt, Shield, Robe, Book, Spellbook | Кожена броня, Верижна риза, Щит, Роба, Книга, Книга със заклинания |
| Explorer's / Entertainer's / Priest's / Burglar's / Scholar's Pack | Комплект за изследовател / за артист / за свещеник / за обирджия / за учен |
| Musical Instrument, Artisan's Tools, Thieves' Tools, Herbalism Kit, Poisoner's Kit, Spell Scroll | Музикален инструмент, Занаятчийски инструменти, Крадешки инструменти, Билкарски комплект, Отровителски комплект, Свитък със заклинание |

### Phase 1–2 small files (proposed)

| EN | BG | where | note |
|----|----|-------|------|
| alignment | мироглед | Alignments | Lawful/Neutral/Chaotic + Good/Evil → Законно/Неутрално/Хаотично + добър/зъл; Unaligned → Без мироглед |
| Common, Common Sign Language, Draconic, Dwarvish, Elvish, Giant, Gnomish, Goblin, Halfling, Orc | Общ, Общ жестов език, Драконов, Джуджешки, Елфически, Великански, Гномски, Гоблински, Полуръстски, Оркски | Languages | |
| Abyssal, Celestial, Deep Speech, Druidic, Infernal, Primordial, Sylvan, Thieves' Cant, Undercommon | Бездънен, Небесен, Глъбинна реч, Друидски, Адски, Първичен, Силвански, Крадешки жаргон, Подземен общ | Languages | Primordial dialects: Аквански, Ауран, Игнан, Терански |
| feat names (Alert, Magic Initiate, Savage Attacker, Skilled, Grappler, Archery, Defense, Great Weapon Fighting, Two-Weapon Fighting) | Бдителен, Посветен в магията, Свиреп нападател, Умел, Борец, Стрелба с лък, Защита, Бой с големи оръжия, Бой с две оръжия | Feats | |
| Ability Score Increase | Увеличение на характеристика | Feats | |
| Darkness | Мрак | Feats `boon-of-the-night-spirit` | |
| Acolyte, Criminal, Sage, Soldier | Послушник, Престъпник, Мъдрец, Войник | Backgrounds | |
| Choose A or B: (A) … (B) | Избери А или Б: (А) … (Б) | Backgrounds | Cyrillic letters in option labels |
| Draconic Ancestor / Elven Lineage / Gnomish Lineage / Giant Ancestry / Fiendish Legacy | Драконов прародител / Елфическо потекло / Гномско потекло / Великански произход / Адско наследство | Subspecies | Drow → Дроу, High Elf → Висш елф, Wood Elf → Горски елф, Forest/Rock Gnome → Горски/Скален гном |
| equipment categories (Adventuring Gear, Equipment Packs, Gaming Sets, Potions, Rings, Staffs, Wands, Wondrous Items …) | Снаряжение за приключения, Комплекти снаряжение, Игрални комплекти, Отвари, Пръстени, Жезли, Пръчици, Чудодейни предмети … | Equipment-Categories | see the file for all 30 |
| Calligrapher's Supplies, Parchment, Crowbar, Pouch, Traveler's Clothes, Healer's Kit | Калиграфски принадлежности, Пергамент, Лост, Кесия, Пътнически дрехи, Лечителски комплект | Backgrounds | Equipment names, check in Equipment |
| poison names | see `bg/5e-SRD-Poisons.json` | Poisons | e.g. Assassin's Blood → Кръв на убиеца, Purple Worm Poison → Отрова от лилав червей |

### Proficiencies (proposed)

| EN | BG | note |
|----|----|------|
| Skill: X / Tool: X / Saving Throw: X | Умение: X / Инструмент: X / Спасително хвърляне: X | X from bg Skills / Ability-Scores (СИЛ, ЛОВ…) |
| All armor | Всякаква броня | |
| Longswords, Rapiers, Scimitars, Shortswords, Whips, Hand crossbows | Дълги мечове, Рапири, Ятагани, Къси мечове, Камшици, Ръчни арбалети | weapon names, check in Equipment |
| Alchemist's / Brewer's / Painter's Supplies | Алхимични / Пиварски / Художнически принадлежности | |
| Carpenter's, Cartographer's, Cobbler's, Glassblower's, Jeweler's, Leatherworker's, Mason's, Potter's, Smith's, Tinker's, Weaver's, Woodcarver's Tools | Дърводелски, Картографски, Обущарски, Стъкларски, Бижутерски, Кожарски, Зидарски, Грънчарски, Ковашки, Калайджийски, Тъкачески, Резбарски инструменти | |
| Cook's Utensils | Готварски прибори | |
| Disguise Kit / Forgery Kit | Комплект за дегизиране / Комплект за фалшифициране | |
| Navigator's Tools | Навигаторски инструменти | |
| Dice, Dragonchess, Playing Cards, Three-Dragon Ante | Зарове, Драконов шах, Карти за игра, Залог на трите дракона | gaming sets |
| Bagpipes, Drum, Dulcimer, Flute, Lute, Lyre, Horn, Pan flute, Shawm, Viol | Гайда, Барабан, Цимбал, Флейта, Лютня, Лира, Рог, Панова флейта, Шалмей, Виола | musical instruments |

### Traits (proposed)

| EN | BG | note |
|----|----|------|
| trait (species) | черта | "this trait" → "тази черта" |
| Breath Weapon | Дихателно оръжие | |
| Cone / Line (area of effect) | Конус / Линия | "15-foot Cone" → "Конус от 15 фута" |
| Damage Resistance: X | Устойчивост на щети: X | X as a noun: Киселина, Студ, Огън, Мълния, Отрова, Некротични |
| Draconic Ancestry / Draconic Flight | Драконов произход / Драконов полет | Draconic Ancestors table → Драконови прародители |
| Cloud / Fire / Frost / Hill / Stone / Storm Giant | Облачен / Огнен / Леден / Хълмов / Каменен / Бурен великан | |
| Hit Point maximum | максимум на Точки живот | "Максимумът ти на Точки живот" |
| character level | ниво на персонажа | |
| carrying capacity | товароносимост | |
| Origin feat | талант за Произход | |
| Tiny clockwork device | Мъничко часовниково устройство | |
| AC 5, 1 HP | КЗ 5, 1 ТЖ | |
| trait names | Прилив на адреналин, Храбър, Джуджешка устойчивост, Джуджешка якост, Феен произход, Гномска хитрост, Полуръстска пъргавина, Изострени сетива, Голяма форма, Късмет, Вроден промъквач, Неземно присъствие, Мощно телосложение, Неумолима издръжливост, Находчив, Умел, Каменна вещина, Транс, Многостранен | |
| Cantrip Versatility / Movement Speed Increase | Гъвкавост на магийките / Увеличена скорост на движение | |

Spell names added for Spells: Chill Touch → Смразяващо докосване, Darkness → Мрак, False Life → Фалшив живот, Hellish Rebuke → Адски укор, Longstrider → Дълга крачка, Mending → Поправяне, Minor Illusion → Малка илюзия, Pass without Trace → Безследно преминаване, Poison Spray → Отровна пръска, Ray of Enfeeblement → Лъч на немощта.

### Equipment (proposed)

All 182 item names are in `bg/5e-SRD-Equipment.json`; the ones most worth a second look:

| EN | BG | note |
|----|----|------|
| "X, Y" names (Clothes, Fine; Lantern, Hooded; Case, Map or Scroll) | "X, y" (Дрехи, изискани; Фенер, с капак; Калъф, за карти или свитъци) | English list-style kept; in running text → Изискани дрехи, Фенер с капак |
| Chain Mail / Chain Shirt / Ring Mail / Scale Mail / Splint / Half Plate / Plate | Ризница / Верижна риза / Броня от халки / Люспеста броня / Шинна броня / Полулатна броня / Латна броня | |
| Padded / Hide / Studded Leather Armor / Breastplate | Подплатена броня / Броня от кожи / Обкована кожена броня / Нагръдник | |
| Club / Greatclub / Maul / Warhammer / War Pick / Light Hammer | Сопа / Голяма сопа / Голям чук / Боен чук / Бойна кирка / Лек чук | |
| Flail / Morningstar / Glaive / Pike / Lance / Trident / Javelin / Dart / Blowgun | Боен цеп / Моргенщерн / Глефа / Пика / Рицарско копие / Тризъбец / Мятащо копие / Стреличка / Духалка | |
| Bolts / Bullets / Needles | Арбалетни стрели / Куршуми / Игли | |
| Ball Bearings / Caltrops | Сачми / Бодливи топчета | |
| Flask / Vial / Jug / Waterskin | Манерка / Шишенце / Кана / Мех за вода | |
| Rations / Tinderbox / Block and Tackle / Spyglass | Провизии / Огниво / Скрипец / Далекоглед | |
| Component Pouch | Кесия за съставки | |
| Holy Water / Potion of Healing / Antitoxin | Светена вода / Отвара за лекуване / Противоотрова | |
| Amulet / Emblem / Reliquary / Orb / Rod / Staff / Wand | Амулет / Емблема / Реликварий / Кълбо / Скиптър / Жезъл / Пръчица | Staff ≠ Quarterstaff (Тояга) |
| SP (silver pieces) | СМ (сребърни монети) | CP → ММ (медни монети) when needed |
| gallon / pint / ounce / cubic foot | галон / пинта / унция / кубичен фут | kept like feet and pounds (A2) |
| Utilize action | действие Използване | |
| Indifferent (attitude) | Безразличен | |
| High Jump / Long Jump | Висок скок / Дълъг скок | |
| extreme cold | силен студ | |
| Gameplay Toolbox | „Инструментариум за играта“ | chapter name |
| Malnutrition / dehydration | „Недохранване“ / обезводняване | |

### Spells (proposed)

All 339 spell names are in `bg/5e-SRD-Spells.json` (they reuse every name already proposed above). Rules wording used in spell text:

| EN | BG | note |
|----|----|------|
| within range | в обхвата | |
| for the duration / until the spell ends | за времетраенето / докато заклинанието не приключи | |
| for each spell slot level above N | за всяко ниво на клетката за заклинание над N | `higher_level` |
| Cantrip Upgrade | Подобряване на магийката | |
| ranged / melee spell attack | атака със заклинание от разстояние / в близък бой | |
| spell save DC / spell attack modifier | КТ на спасителното хвърляне срещу заклинанията ти / модификатор за атака със заклинание | |
| spellcasting ability modifier | модификатор на заклинателната характеристика | |
| taking X damage on a failed save or half as much damage on a successful one | като получава X щети при неуспешно спасително хвърляне или половината от тези щети при успешно | |
| Sphere / Cube / Cylinder / Emanation | Сфера / Куб / Цилиндър / Излъчване | "5-foot-radius Sphere" → "Сфера с радиус 5 фута" |
| Difficult Terrain | Труден терен | |
| Death Saving Throws | Спасителни хвърляния срещу смърт | |
| Challenge Rating | Степен на опасност (СО) | |
| Astral / Ethereal Plane | Астрален / Етерен план | |
| Aberration, Beast, Celestial, Construct, Elemental, Fey, Plant | Аберация, Звяр, Небесен, Конструкт, Елементал, Фея, Растение | creature types |
| Friendly / Indifferent / Hostile | Дружелюбен / Безразличен / Враждебен | attitudes |
| casting time / range / duration values | Действие, Бонус действие, Реакция, …; Себе си, Докосване, Видимост, Специален, Неограничен; Мигновено, до 1 минута, Докато не бъде разсеяно | |
| Overgrowth / Enrichment (Plant Growth) | Буен растеж / Обогатяване | |
| Stat block lines | Хвърляне за атака в близък бой: …, обсег 5 фута. Попадение: … | first used in `animate-objects`; reuse in Monsters |
| Bane / Dream | Злощастие / Съновидение | renamed to avoid clashes with Hex (Проклятие) and Sleep (Сън) |
| Heavily Obscured | Силно затъмнен | spells batch 2 |
| Upper Planes / Elemental Planes | Горните планове / Елементалните планове | |
| Feywild / Shadowfell | Царството на феите / Царството на сенките | |
| Ghoul / Ghast / Wight / Mummy / Skeleton / Zombie | Гул / Гаст / Уайт / Мумия / Скелет / Зомби | check in Monsters |
| Copper Piece | Медна монета | |
| vehicle | превозно средство | |
| Using a Higher-Level Spell Slot | Използване на клетка за заклинание от по-високо ниво | inline label in `cure-wounds` |
| Study action | действието Изучаване | spells batch 3 |
| Passive Perception | Пасивно Възприятие | |
| Border Ethereal / Outer Planes | Етерната граница / Външните планове | |
| Recharges after a Long Rest | Презарежда се след Дълга почивка | stat blocks; reuse in Monsters |
| Wisdom Saving Throw: DC … Failure: | Спасително хвърляне за Мъдрост: КТ … Провал: | stat blocks; reuse in Monsters |
| Bat, Cat, Frog, Hawk, Lizard, Octopus, Owl, Rat, Raven, Spider, Weasel | Прилеп, Котка, Жаба, Ястреб, Гущер, Октопод, Бухал, Плъх, Гарван, Паяк, Невестулка | familiar forms; check in Monsters |
| Otherworldly Steed | Неземен жребец | |
| reach (melee) | досег | as in Weapon-Properties `reach` = Досег; "within reach" → "в досега си". Never "обсег" |
| Attunement | Настройване | spells batch 4 (`greater-restoration`) |
| explosive rune / spell glyph (Glyph of Warding) | взривна руна / руна със заклинание | |
| Giant Insect | Гигантско насекомо | stat block; centipede / spider / wasp → стоножка / паяк / оса |
| demiplane | полуплан | spells batch 5 (`imprisonment`, `maze`) |
| extradimensional (space, dwelling) | извънпространствен | `magnificent-mansion` |
| trigger (Glyph of Warding, Magic Mouth, Imprisonment) | задействане / условие | |
| Divination spell (school named in text) | заклинание за Прорицание | school name capitalised, as in English |
| scrying sensor | сензор за ясновидство | `nondetection`, `private-sanctum` |
| Riding Horse (stat block) | Ездитен кон | `phantom-steed`; check against Monsters later |
| Elemental Plane of Fire / Nine Hells | Елементалният план на огъня / Деветте ада | `plane-shift` |
| Failed Save: / Successful Save: / Additional Effects: (Prismatic tables) | Неуспешно спасително хвърляне: / Успешно спасително хвърляне: / Допълнителни ефекти: | |
| Red, Orange, Yellow, Green, Blue, Indigo, Violet (rays/layers) | Червено, Оранжево, Жълто, Зелено, Синьо, Индиго, Виолетово | |
| Influence / Search (actions) | действието Влияние / Търсене | `speak-with-animals`, `spike-growth` |
| Stable (0 HP) | Стабилен | `spare-the-dying` |
| Verbal / Somatic component | Вербален / Соматичен компонент | `silence`, `slow` |
| Draconic Spirit (stat block); Rend; Shared Resistances | Драконов дух; Разкъсване; Споделени устойчивости | `summon-dragon` |
| Resistances / Immunities (stat-block labels) | Устойчивости / Имунитети | |
| Material Plane | Материалният план | `teleportation-circle` |
| sigil sequence | последователност от знаци | `teleport`, `teleportation-circle` |
| Teleportation Outcome table: Mishap, Similar Area, Off Target, On Target | Резултат от телепортирането: Злополука, Подобна област, Встрани от целта, Точно в целта | |
| Legendary magic item / Artifact | Легендарен магически предмет / Артефакт | `wish`; check against Magic-Items later |
| tarrasque | тараск | `sequester`; check against Monsters later |

### Magic-Items

All 277 item names are in `bg/5e-SRD-Magic-Items.json`. Patterns and terms:

| EN | BG | note |
|----|----|------|
| Wondrous Item / Potion / Ring / Rod / Staff / Wand / Scroll | Чудодеен предмет / Отвара / Пръстен / Скиптър / Жезъл / Пръчица / Свитък | `desc[0]` type lines; matches Equipment-Categories |
| Armor (…) / Weapon (…) / Any Simple or Martial / Any Melee Weapon | Броня (…) / Оръжие (…) / всяко Просто или Бойно / всяко Оръжие за близък бой | |
| X of Y (Cloak of Protection, Ring of Invisibility) | X на Y-та (Наметало на защитата, Пръстен на невидимостта) | "for doing" items → "за" (Ring of Water Walking → Пръстен за ходене по вода) |
| -kind (Boots/Cloak of Elvenkind, Belt of Dwarvenkind) | на елфическия / джуджешкия род | |
| Bag of Holding / Handy Haversack / Portable Hole | Бездънна торба / Удобна раница / Преносима дупка | |
| Spellcaster (limited-to) | Заклинател | |
| rarity: Common / Uncommon / Rare / Very Rare / Legendary / Artifact | Обикновен / Необичаен / Рядък / Много рядък / Легендарен / Артефакт | only in running text and tables; `rarity.name` stays English (O8) |
| until the next dawn / regains … daily at dawn | до следващата зора / … всеки ден на зазоряване | |
| command word | команда | |
| Inner / Outer Plane; Plane of Air/Earth/Fire/Water | Вътрешен / Външен план; Планът на въздуха/земята/огъня/водата | |
| Abyss, Acheron, Arborea, Arcadia, Beastlands, Bytopia, Carceri, Elysium, Gehenna, Hades, Limbo, Mechanus, Mount Celestia, Nine Hells, Pandemonium, Ysgard | Бездната, Ахерон, Арборея, Аркадия, Земите на зверовете, Битопия, Карцери, Елисий, Геена, Хадес, Лимбо, Механус, Планината Селестия, Деветте ада, Пандемониум, Исгард | |
| creature types, plural (Aberrations … Undead; Monstrosities, Oozes) | Аберации … Немъртви; Чудовищности, Слузести | `ammunition-of-slaying` |
| Bag of Tricks beasts; Treant, Shrieker Fungi, Bulette, Mummy, Mummy Lord; Water/Fire/Air Elemental | Невестулка, Гигантски плъх, Язовец … Тигър; Треант, Пищящи гъби, Булет, Мумия, Мумия-владетел; Воден/Огнен/Въздушен елементал | check all against Monsters later |
| giant kinds: hill, frost, stone, fire, cloud, storm | хълмов, леден, каменен, огнен, облачен, бурен | |
| duergar | дуергар | |
| Dexterity (in running text) | Ловкост | not "Сръчност"; Sleight of Hand → Бързи ръце (Skills) |
| Primordial dialects Auran / Terran / Ignan / Aquan | Ауран / Теран / Игнан / Акуан | `ring-of-elemental-command` |
| Elemental Plane of Air | Елементалният план на въздуха | |
| Lightly Obscured | Леко затъмнен | pairs with Силно затъмнен |
| NPC | НИП (неигрален персонаж) | `mysterious-deck` |
| XP / PB (stat block CR line) | ОО / БВ | Avatar of Death; reuse in Monsters |
| stat block head: size + type, alignment | *Среден Немъртъв, Неутрално зъл* | Avatar of Death; reuse in Monsters |
| ability rows in stat blocks | СИЛ / ЛОВ / ИЗД / ИНТ / МЪД / ХАР | from Ability-Scores |
| Traits / Actions (stat block headings) | Черти / Действия | |
| Incorporeal Movement | Безплътно движение | |
| Retributive Strike | Възмездителен удар | staffs of power / the magi |
| Regaining Charges | Възстановяване на заряди | |
| Charge Cost (table head) | Цена в заряди | |
| Mysterious Deck cards | Равновесие, Комета, Тъмница, Евриала, Съдби, Пламъци, Глупак, Скъпоценен камък, Шут, Ключ, Рицар, Луна, Загадка, Мошеник, Разорение, Мъдрец, Череп, Звезда, Слънце, Нокти, Трон, Пустота | |
| golems: clay, flesh, iron, stone | Глинен, Голем от плът, Железен, Каменен | check against Monsters later |
