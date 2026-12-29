# Writing names into a project

Use the generator at authoring time. Check the target project's schema and
playable races before writing quest text, presets or seed data. Keep the
project's runtime independent of the installed skill.

## MUD projects with a separate registry

Apply these mappings only if the target project uses `world/rules/namegen.py`
with `world/lore/names.py` and confirms the same playable races. In that
layout, the registry reads `third_party/fantasy-namegen/`. Editing the skill's
copy leaves the runtime corpus unchanged.

The original MUD maps `human` to `fantasy-human`, `elf` to `fantasy-elf` and
`beastfolk` to `fantasy-orc`. It reserves dwarf and halfling names for
background lore unless the user requests otherwise.

## Author credits

If the target file requires an author or copyright line, use the user's
supplied name and email first. Resolve missing fields independently in the
target project's working directory before generating the file.

- For `{AUTHOR_NAME}`, read `git config --get user.name`.
- For `{AUTHOR_EMAIL}`, read `git config --get user.email`.
- For `{YEAR}`, use the current year.

Ask the user if Git is unavailable for a required lookup, a required field is
blank or the identity is unclear. Write the resolved values into the file.
Check that no placeholders or runtime Git lookups remain. Keep the corpus
credit separate from the file author's identity.
