---
name: fantasy-name-generator
description: Generate and explain fantasy character names in Traditional Chinese (zh-TW) with original spellings and etymologies. Use when naming or renaming characters, NPCs, or monsters, or when writing lore, quests, presets, or seed data that need personal names for a MUD, tabletop RPG, or other fantasy setting.
license: GFDL-1.3-or-later
compatibility: Requires Python 3.8 or newer. Standard library only, with no installed packages and no network access; the name corpus is bundled and must never be re-fetched.
allowed-tools: Bash(python3:*) Read
metadata:
  author: Jim Chen <Jim@ChenJ.im>
  code-license: GPL-3.0-or-later
  code-license-covers: scripts/
  data-license: CC-BY-4.0
  data-license-covers: Inknomu's annotations, grouping and editorial work in assets/corpus/
  data-source: https://inknomu.com/namegen/fantasy
  data-notice: assets/corpus/THIRD_PARTY_NOTICES.md
---

# Fantasy Name Generator

## Generate candidates

Start with the character's background and the setting's naming rules. If the
race is unclear, run `python3 scripts/namegen.py --list-packs` to compare
the five packs, their pool sizes and naming conventions. Use the project's
rules when they differ from the corpus.

Run the [generator](scripts/namegen.py) from the skill directory or use its
absolute path. Generate roughly three candidates per name needed.

```bash
python3 scripts/namegen.py --race elf --sex female -n 8
```

The default run returns five candidates in `full` format. Each includes the
zh-TW display name, original spelling, given-name pool and meanings of both parts.

- `--race` accepts `human`, `elf`, `dwarf`, `orc` (also `beastfolk` or `half-orc`) and `halfling` (also `hobbit`). The default `random` picks one pack per run. Run each pack separately for a mixed party. An unknown race is an error.
- `--sex` selects `female`, `male` or `neutral`. An omitted or unrecognized value picks a pool independently for each candidate. Check the pool in the output when the choice matters.
- `-n` or `--count` takes a positive integer. To repeat a batch, record the `--seed` string and other arguments with the generator, corpus and Python versions.
- Use `--format plain` for one display name per line or `--format json` for separate name parts and their annotations.

## Select names that fit the character

Compare both meanings with the character's history. For example, `Coldwater`
(`寒水`) refers to a cold water source. It fits a guard from a frontier
spring better than a choice based on sound alone. Check any given-name note
(`given.note_zh` in JSON) for gender usage or word formation. Distinguish the
corpus explanation from your interpretation.

The script always pairs a given name with a surname. Apply the relevant
convention when deciding which parts to present.

- **Humans** inherit surnames. For children born outside marriage, select a landscape surname such as Snow, Rivers or Stone that matches their birthplace.
- **Elves** use a clan or dwelling compound. Exile, relocation or a coming-of-age rite can change the second element.
- **Dwarves** use formal clan names that reflect a family craft such as forging or mining. Familiar forms may use a patronymic instead.
- **Orcs and beastfolk** earn the right to a tribal totem or battle honour through combat or hunting. For an unproven character, use the given name alone in both languages.
- **Halflings** inherit a family trade name or a nickname based on appearance or temperament. Neighbours may use it to tease them.

## Check the shortlist

1. Check the rendered `名‧姓` against the target field or combat log, including the separator. Human surnames such as `Snow` (`雪原`) average about two characters because the corpus translates their meaning. Other packs use phonetic renderings averaging about five, with up to eight for `Skullcrusher` (`斯庫爾克魯斯赫爾`). Pick a shorter name instead of truncating it.
2. Check for repeated display names after any edits and against the existing cast. The generator retries collisions within a batch until it reaches a retry limit. `--allow-duplicates` skips that filter.
3. Present a shortlist with the original spelling beside each zh-TW name. Explain which meaning or custom supports each choice and let the user choose.

Before saving names as game data, check the project's schema and playable
races. Generate names during authoring so the game can run without the skill.

When publishing or adapting corpus material, credit 弄墨 Inknomu under
CC BY 4.0 as described in the [corpus notice](assets/corpus/THIRD_PARTY_NOTICES.md).

If the generator reports a corpus error, check the installed [corpus](assets/corpus/)
and restore missing files from the same skill version. Never fetch the corpus
from the website.
