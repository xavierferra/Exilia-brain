---
name: dnd-companion
description: D&D 5e 2024 campaign companion. Use this skill when the user wants to: add or look up D&D 5e 2024 rules discovered during play; add or query world lore including factions, places, events, and deities; manage character profiles for the player character, party members, or NPCs including extracting appearance details from reference images; rewrite raw session notes into an in-character narrative written from the player character's voice and perspective; or generate DALL-E image prompts to illustrate campaign scenes, character portraits, or events. Trigger keywords: D&D, 5e, session notes, compendium, lore, character sheet, in-character, image prompt, spell, combat rule, campaign, Exilia.
---

# D&D 5e 2024 Companion

This skill manages a growing D&D 5e 2024 knowledge base stored as markdown files
in the project. All game data lives outside this skill folder under `compendium/`,
`characters/`, and `sessions/`.

## Five Capabilities — Routing Table

| Capability | Trigger phrases | Reference file to load |
|---|---|---|
| Rules Compendium | "add this rule", "how does X work", "what's the rule for" | `skills/dnd-companion/references/rules-guide.md` |
| Lore Compendium | "note this lore", "what do we know about X", "add this faction/place" | `skills/dnd-companion/references/lore-guide.md` |
| Character Management | "update my character", "add NPC", "describe her from this image", "track party member" | `skills/dnd-companion/references/character-guide.md` |
| Session Notes Rewrite | "rewrite my notes", "write this in character", "narrative for session" | `skills/dnd-companion/references/session-rewrite-guide.md` |
| Image Prompt | "generate a DALL-E prompt", "illustrate this scene", "image prompt for", "draw" | `skills/dnd-companion/references/image-prompt-guide.md` |

A single request may span multiple capabilities (e.g., "rewrite session notes and generate an image for the finale"). Handle each in sequence, loading each reference file as needed.

## Core Workflow

1. **Identify** which capability (or capabilities) apply.
2. **Load** the corresponding reference file — read it before proceeding.
3. **Read existing data first** — check the `_index.md` in the relevant folder to see what already exists, then read specific files as needed. Never write blindly.
4. **Write or update** the file following the format in the reference exactly.
5. **Update `_index.md`** if a new file was created.
6. **Confirm and suggest commit** — summarize what changed and propose a git commit message.

## Handling Partial Knowledge

This knowledge base is intentionally incomplete. It grows as the player discovers things.

- Never fabricate rules, lore, or character details not provided by the user.
- Mark uncertain information with: `> **Note:** Unconfirmed — verify in play.`
- If asked about something not in the compendium, say so clearly and offer to add it when the user provides details.
- Entries can and should be updated as knowledge is refined over time.

## File Paths (project root)

```
compendium/rules/              D&D 5e 2024 rules (one file per topic)
compendium/lore/               World lore
compendium/lore/factions/      Factions, guilds, organizations
compendium/lore/places/        Locations
compendium/lore/events/        Historical events and prophecies
compendium/lore/deities/       Gods and religious orders
characters/player/             Player's own character(s) — primary source for voice + appearance
characters/party/              Other player characters
characters/npcs/               Notable NPCs
sessions/session-NNN/          Session folders
sessions/session-NNN/raw-notes.md      Raw notes from play
sessions/session-NNN/narrative.md      In-character narrative rewrite
```

## Index File Convention

Every data folder has `_index.md` listing entries as:
```
- [Entry Name](filename.md) — one-line summary
```
Always read `_index.md` before creating a new file. Always update it after creating one.

## Edition Note

This campaign uses **D&D 5e 2024**. When rules differ from classic 5e, the 2024 version is authoritative. Record what the user tells you — do not substitute remembered classic 5e rules.
