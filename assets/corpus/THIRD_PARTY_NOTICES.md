# Third-Party Corpus: Fantasy Name Packs

弄墨 Inknomu (<https://inknomu.com/>) compiled the corpus for
角色姓名產生器（奇幻名字產生器） from public statistics and literature. The bundled copy comes from
<https://inknomu.com/namegen/fantasy>, retrieved on 2026-12-30 after the
site update of 2026-12-27.

Inknomu licenses the meaning annotations, grouping into packs and editorial
work under Creative Commons Attribution 4.0 International (CC BY 4.0).
When publishing or adapting this material, credit 弄墨 Inknomu and include
the source URL and the license URL <https://creativecommons.org/licenses/by/4.0/>.
Indicate any changes and retain existing modification notices.

## Bundled files

- The [five packs](packs/) contain 174 surnames and 1,100 given names.
- The [region configuration](regions/fantasy.json) lists six upstream sources, including the Poetic Edda’s dwarf catalogue, scholarship on Tolkien’s word formation and George R. R. Martin’s naming style.
- The [rendering table](translit/fantasy.json) maps 1,263 tokens to Traditional Chinese. The five packs use 1,261 of them.

Use the bundled copy in builds and CI. Never download the corpus during
generation or builds. Record the retrieval date for any manual update.
