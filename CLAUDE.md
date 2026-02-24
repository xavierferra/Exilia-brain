# Exili-brain — D&D 5e 2024 Campaign Knowledge Base

This repository is the living knowledge base for an ongoing D&D 5e 2024 campaign.
The player (not DM) feeds information gradually as it is discovered during sessions.

## Project Layout

```
compendium/rules/       D&D 5e 2024 rules as learned during play
compendium/lore/        World lore: factions, places, events, deities
characters/player/      The player's own character(s)
characters/party/       Other player characters
characters/npcs/        Notable NPCs encountered
sessions/               Raw notes and narrative rewrites, one folder per session
skills/dnd-companion/   The Claude Code skill definition (do not store game data here)
```

## Conventions

1. All compendium and character files are markdown. Each topic gets its own file.
2. Every data folder has a `_index.md` listing all entries with a one-line summary.
   Always read `_index.md` first, and always update it when creating a new entry.
3. Knowledge is partial and grows over time. Never assume anything is complete.
4. The player's character profile at `characters/player/` is the source of truth
   for voice, personality, and appearance used in session rewrites and image prompts.
5. Session folders are numbered sequentially: `sessions/session-001/`, `sessions/session-002/`, etc.
   Each contains `raw-notes.md` (as taken during play) and `narrative.md` (in-character rewrite).

## D&D Edition

This campaign uses **D&D 5e 2024** (the 2024 revised edition).
When rules differ between classic 5e and 2024, always record and apply the 2024 version.

## Git Workflow

Commit frequently. Each session's notes, new compendium entries, and character updates
should be committed together with a descriptive message. Example:
  `Session 3: add Thornwall faction lore + update Mira's spells`
