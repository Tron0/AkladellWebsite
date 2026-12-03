# AD&D 1e class and race audit

**Status:** Pending review / implementation.  
**Scope:** Class identity, racial abilities, advancement, and missing rules in Akladell. These are development notes, not adopted rules. Preserve intentional house rules (including the Law/Chaos cosmology, renamed classes, the Specialist skill system, and the martial arts subsystem).

Reviewed: [rules.md](rules.md), [spells.md](spells.md), and the active race list. The original Druid challenge already exists in the source; it needs completion rather than a second rule.

## Priority 1 — requested changes and play-critical gaps

### Grimalkin — Wilder ([race rules](rules.md#L120-L150))

- [ ] Explicitly state that while in Wilder form the Grimalkin attacks others, enemies and allies alike, until the duration ends.
- [ ] Specify the duration, target selection (including when there are no eligible targets), how reversion works, and whether it can be voluntarily ended.
- [ ] Define what happens to worn/carried equipment when changing into Chester or Wilder form.

### Druid ([class rules](rules.md#L2217-L2356))

- [ ] Complete the existing 12th–14th-level advancement hierarchy. Nine positions at 12th, three at 13th and one at 14th; allow advancement into a vacant position, otherwise require the candidate to defeat an incumbent.
- [ ] Specify the challenge format (magical or physical contest, not necessarily lethal), adjudication, timing, and consequences of losing. Consider the 1e loss-of-rank/XP rule; reconcile this with Akladell's training and XP rules.
- [ ] Decide whether the hierarchy is regional or global. In the 1e PHB the titles are Druid, Archdruid, Great Druid; Akladell currently uses Druid, Great Druid, Archdruid.
- [ ] Add the secret Druidic language; decide whether to grant additional woodland languages at higher levels.
- [ ] Add identification of ordinary animals and clarify that movement through natural undergrowth leaves no discernible trail. Akladell currently grants the other identification abilities at level 2; retain that timing if intentional (1e grants them at level 3).
- [ ] Consider +2 to saving throws against fire and electricity.
- [ ] Add subordinate Druids/followers at the upper ranks and define the existing natural stronghold benefit.
- [ ] Correct the Known Spells paragraph, which currently refers to Law Mages and Read Law Magic. Specify the Druid's actual starting spells and learning method.

### Monk ([class rules](rules.md#L2357-L2503))

- [ ] Add mandatory challenges for advancement to the restricted master ranks from level 8 onward, inspired by 1e. Define the number of seats per rank, vacancies, permissible unarmed combat, whether magic is prohibited, and consequences of victory or defeat.
- [ ] Reconcile the challenge with the level-7 name-level training rules; independent training must not bypass a required challenge.
- [ ] Add the option to establish a monastery and attract disciples from level 8. Consider the original model of 2–5 novices initially and further disciples as the master advances.
- [ ] Complete Slow Fall: consider unlimited falling distance at level 13 if within 8 feet of a wall or comparable surface and able to make contact during descent. Clarify the proximity requirements for levels 4 and 6.
- [ ] Define how the Surprise column's +0 to +4 bonuses apply to Akladell's individual d6 surprise rolls.
- [ ] Review the per-day limits on Magical Resistance and Magical Damage and Charm Resistance. The PHB's original damage mitigation has no such daily cap; retain the restriction only if intentional for balance.

### General rules

- [ ] **Banishing Undead:** define the roll (d20), T (automatic turning), D (destruction), dash (impossible), number affected, duration, retry restrictions, and how fiends are resolved. Decide whether additional rules for powerful undead are required. [Law Mage table](rules.md#L2142-L2162).
- [ ] **Multiclassing:** reconcile unrestricted multiclass spellcasting and best-class armor permissions with dual-class armor/spellcasting restrictions. Clarify whether a character can cast Chaos/Illusion spells or use restricted class powers in otherwise permitted armor. [Multiclassing and dual-classing](rules.md#L484-L704).
- [ ] **Character creation:** clarify whether the quick creation guide's Human-only instruction is intentional for the current campaign or should permit the other active races. [Quick creation](rules.md#L1-L46).
- [ ] **Spell lists:** finish Illusionist and Druid spells beyond 1st level to match the advancement tables, or explicitly mark unimplemented content. [Spell lists](spells.md).
- [ ] **Spell memorization:** specify rest, preparation time, and replenishment of spell slots, including what happens if preparation is interrupted.
- [ ] **Magic items:** specify class eligibility for scrolls, wands, staves, rods and other class-restricted items; reconcile the Enchanter and Monk's existing exceptions.

## Priority 2 — restore distinctive class features

### Ranger ([class rules](rules.md#L1914-L2069))

- [ ] Add underground tracking; distinguish following a recently observed creature through corridors, doors, stairs, and secret passages from outdoor tracking.
- [ ] Consider the 1e ability to surprise opponents on 3-in-6 in suitable circumstances. Adapt to the existing surprise system and determine whether allies benefit.
- [ ] Consider extending Fighter's Fighting the Unskilled to Ranger (and Inquisitor). Preserve the current distinct-target restriction unless deliberately revising it.
- [ ] Add name-level followers at level 10, including unusual wilderness companions where appropriate.
- [ ] Consider limited use of certain divination/scrying items at level 10.
- [ ] Decide explicitly whether the Ranger remains non-magical; 1e grants Druid spells from level 8 and Magic-User spells from level 9. Keeping the Akladell Ranger non-magical is a valid design choice.

### Inquisitor ([class rules](rules.md#L1798-L1913))

- [ ] Consider a special warhorse or equivalent mount from level 4, with a quest or institutional connection.
- [ ] Consider special benefits from a Holy Sword (e.g. suppressing hostile magic), subject to item design and the existing protection aura.
- [ ] Consider extending Fighting the Unskilled to the Inquisitor.
- [ ] Define a code of conduct based on the Inquisitor's order and consequences for violating it; do not import 1e's moral alignment requirements verbatim.

### Specialist ([class rules](rules.md#L3234-L3395))

- [ ] Grant Thieves' Cant automatically, or grant it to Specialists with an appropriate criminal background. It currently appears in the random language list.
- [ ] Clarify the distinction between the Moving Quietly talent and the Stealth skill, including when a roll is required.
- [ ] Specify whether Read Scrolls permits Law and Chaos scrolls or only certain categories.
- [ ] Add an optional name-level guild/hideout and apprentices.

### Barbarian ([class rules](rules.md#L1702-L1797))

- [ ] Consider first aid and improved natural healing, environmental concealment, and an instinctive ability to detect magical or illusory phenomena.
- [ ] Review the original Unearthed Arcana resistance and equipment restrictions as optional design inspiration. Avoid blanket restrictions on cooperation with spellcasters unless desired.
- [ ] Consider the ability to gather a tribal warband/horde at higher levels (UA has a level-8 horde ability).
- [ ] Correct the copied Fighting the Unskilled description to refer to the Barbarian, or put the shared rule in one place.

## Priority 3 — name-level institutions and followers

Akladell already has [name levels and independent training](rules.md#L3510-L3594). Consider expanding these into optional campaign-world benefits with requirements for land, resources, patronage, reputation, and upkeep. These are proposed Akladell adaptations, not a verbatim list of 1e entitlements.

| Class | Proposed level | Institution / following |
| --- | ---: | --- |
| Chaos Mage | 11 | Wizard's tower, laboratory, apprentices |
| Illusionist | 10 | Academy and apprentices |
| Enchanter | 9 | Fairy court or magical sanctuary |
| Fighter | 9 | Stronghold, soldiers, and revenue |
| Barbarian | 9 | Warband or tribal following |
| Inquisitor | 9 | Chapterhouse and religious order |
| Ranger | 10 | Wilderness followers and companions |
| Law Mage | 9 | Temple and congregation |
| Druid | 12 | Sacred grove and subordinate Druids |
| Monk | 8 | Monastery and disciples (name-level training begins at 7) |
| Skald | 11 | College or archive (already present) |
| Specialist | 10 | Guild, hideout, and apprentices |

- [ ] Define requirements, costs, follower types/numbers, loyalty and upkeep for each institution. Avoid guaranteeing a stronghold simply upon reaching the listed level.
- [ ] Integrate with existing hireling, henchman and training rules.
- [ ] Retain the existing Skald college and archive benefit as a useful example.

## Races

The active races are Human, Elf, Avian, Orc and Grimalkin. The old race material is in [unusedrules.md](unusedrules.md); do not reintroduce inactive races without a separate design decision.

- [ ] **Elf:** consider passive concealed-door detection (1-in-6 in 1e). Review infravision, sleep/charm resistance, sword/bow bonuses and conditional surprise as optional imports; the existing fairy immortality, glamours and spell saves already distinguish and empower Akladell Elves.
- [ ] **Elf and Grimalkin:** clarify eligibility for resurrection and Raise Dead. 1e Elves cannot be restored by ordinary Raise Dead; this is a setting decision for Akladell's immortal fairy races.
- [ ] **Orc:** define whether Guide applies only to becoming lost in wilderness-like terrain or also to navigating mapped/unmapped dungeon passages.
- [ ] **Avian:** define which hidden features and traps Bird's Eye View can reveal upon entering a room; clarify whether visual detection is required.
- [ ] **Human:** no additional ability necessary if exclusive human dual-classing is intended.

## Reference notes

- AD&D 1st edition, *Players Handbook* (1978), race and class descriptions, especially Druids (pp. 21–22), Fighters/Paladins/Rangers (pp. 22–25), Magic-Users/Illusionists/Thieves (pp. 25–30), Monks (pp. 30–32). See [PHB reference](https://anyflip.com/ginzr/hqzs/basic/).
- AD&D 1st edition, *Dungeon Masters Guide* (1979), for adjudicating turning, training, followers and domain play.
- AD&D 1st edition, *Unearthed Arcana* (1985), Barbarian and fighter subclass abilities; [attack-rate reference](https://www.1eonline.info/7ua/apmrt.htm).
- *Oriental Adventures* (1985) for the existing martial arts approach; *Dolmenwood* and *Lamentations of the Flame Princess* for design inspiration rather than 1e compliance.

Exact numerical rules should be checked against the relevant books before implementation. This audit is a backlog of questions and proposals, not a comprehensive numerical balance pass or spell-by-spell comparison.
