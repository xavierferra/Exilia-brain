# World Lore Compendium Guide

## Purpose
Track world lore, factions, places, significant events, and deities discovered
during play. Stored in `compendium/lore/` with subfolders by category.

## Choosing the Right Subfolder

| Content | Folder |
|---|---|
| Organizations, guilds, cults, noble houses, governments | `compendium/lore/factions/` |
| Cities, towns, dungeons, regions, forests, planes | `compendium/lore/places/` |
| Historical events, battles, disasters, prophecies | `compendium/lore/events/` |
| Gods, demigods, religious orders, cults | `compendium/lore/deities/` |

## Adding a Lore Entry

### Step 1 — Check for duplicates
Read the relevant subfolder's `_index.md` and the master `compendium/lore/_index.md`.
If an entry already exists, update it rather than creating a duplicate.

### Step 2 — Choose a filename
Lowercase kebab-case matching the entry name:
`iron-veil-guild.md`, `city-of-thornwall.md`, `the-sundering.md`, `solara.md`

### Step 3 — Write the entry

```markdown
# [Name]

**Category:** [Faction / Place / Event / Deity / Other]
**First encountered:** Session [NNN]
**Status:** [Active / Historical / Destroyed / Unknown]

## Overview

[What the party knows. Be specific about what is confirmed vs. rumored.]

## Known Details

- Detail one
- Detail two

## Connections

- **Related to:** [Link to other lore entries if known]
- **Allies / Enemies:** [If applicable]

## Session References

- Session [NNN]: [Brief note on when and how this was learned]

> **Note:** Partial — more details expected.
```
*Use the Note line only when the entry is incomplete.*

### Step 4 — Update both index files
- The subfolder `_index.md` (e.g., `factions/_index.md`)
- The master `compendium/lore/_index.md`

## Querying Lore

1. Read `compendium/lore/_index.md` first (master index)
2. If needed, read the subfolder `_index.md`
3. Read and summarize the specific entry
4. If not found: say so — **never invent lore** not provided by the user

## Updating Existing Entries

When the party learns more about something already in the compendium:
1. Read the existing entry
2. Add new details to the relevant section
3. Add a new line to Session References
4. If a "Partial" note is no longer needed, remove it
