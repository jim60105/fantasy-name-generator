# Fantasy Name Generator

**English** · [正體中文](README.zh.md)

Fantasy Name Generator helps an AI assistant suggest fantasy character names in Traditional Chinese as used in Taiwan. Each suggestion pairs the Chinese name with its original spelling and explains how the name fits the character.

## Choosing a name

The [Python generator](scripts/namegen.py) draws from 174 surnames and 1,100 given names across five naming traditions. It looks up the Chinese rendering and meaning of each part, so there’s no need to work out a transliteration or look up the roots of each candidate separately.

The assistant follows the [skill’s naming guidance](SKILL.md) to narrow the results to a shortlist. For example, the generator always supplies a surname, but orcs and beastfolk earn the right to use a clan name through combat or hunting. Until then, the assistant recommends the given name alone.

## How the generator works

Each batch draws from one naming tradition, even when the generator chooses it at random. This keeps the alternatives consistent for a single character. A party with humans, elves, dwarves, orcs and halflings needs a separate run for each group.

The default output includes the meanings and naming conventions. Plain text gives one Chinese name per line. For game data, JSON keeps the original spelling and Chinese rendering of each part in separate fields.

The generator runs offline with a fixed copy of the corpus. To reproduce a batch, the assistant can reuse the same random seed and arguments with the same versions of Python, the script and the corpus.

The generator redraws duplicate names within a batch, but duplicates can remain once it reaches the retry limit. Since the script does not read the cast list, the assistant also checks the shortlist against existing characters when that list is available.

## Installation

The generator requires Python 3.8 or later and uses only the standard library. Run this command in the target project to install the skill:

```sh
npx skills add jim60105/fantasy-name-generator
```

Add `-g` to install at the user level for use across projects:

```sh
npx skills add jim60105/fantasy-name-generator -g
```

## License

Copyright © 2026 Jim Chen.

Permission is granted to copy, distribute and/or modify the Fantasy Name Generator skill instructions and accompanying documentation under the terms of the [GNU Free Documentation License](LICENSE), Version 1.3 or any later version published by the Free Software Foundation (`GFDL-1.3-or-later`), with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.

The Python generator uses the [GNU General Public License](scripts/COPYING), version 3 or later (`GPL-3.0-or-later`).

弄墨 Inknomu compiled the corpus and licenses its meaning annotations, grouping into packs and editorial work under Creative Commons Attribution 4.0 International (`CC-BY-4.0`). When publishing or adapting this material, credit the creator, include the source and license links, and indicate any changes. The [corpus notice](assets/corpus/THIRD_PARTY_NOTICES.md) lists the links and upstream sources.
