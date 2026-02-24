# Rules Compendium Guide

## Purpose
Store and retrieve D&D 5e 2024 rules as the player learns them during sessions.
Rules live in `compendium/rules/` — one file per topic.

## Adding a Rule

### Step 1 — Check for an existing file
Read `compendium/rules/_index.md`. If a relevant topic file exists, update it.
If not, create a new file.

### Step 2 — Choose a filename
Lowercase kebab-case, named by topic:
`action-economy.md`, `grappling.md`, `concentration.md`, `weapon-mastery.md`

### Step 3 — Write the entry using this format

```markdown
# [Topic Name]

*D&D 5e 2024*

## [Subtopic or Rule Name]

[Plain-language description of the rule as learned during play.]

**Key points:**
- Point one
- Point two

**Source:** [Rulebook page / DM ruling / observed in session NNN]

> **Note:** Unconfirmed — verify in play.
```
*Use the Note line only when the rule is uncertain.*

### Step 4 — Update `_index.md`
Add a line: `- [Topic Name](filename.md) — one-line summary`

## Querying a Rule

1. Read `compendium/rules/_index.md`
2. Identify the relevant file and read it
3. Summarize the relevant section
4. If not found: say so clearly, offer to add it when the user provides details

## 2024 Edition — Key Differences to Watch For

The 2024 PHB revises several classic 5e rules. Record accurately if they come up:

| Topic | 2024 Change |
|---|---|
| Grapple / Shove | Now Attack options, not Actions |
| Weapon Mastery | New properties added per weapon type |
| Spell lists | Each class now has its own list (no more shared lists) |
| Ability Score Increases | Come from Background, not race |
| Unarmed Strike | Now a Light weapon, uses Strength or Dexterity |
| Concentration saves | Flat DC 10 or half damage, whichever is higher |
| Long rest | Requires only 1 hour of sleep within the 8 hours |

If the user provides a rule that matches one of these, record it as told — their DM or table may use specific rulings.
