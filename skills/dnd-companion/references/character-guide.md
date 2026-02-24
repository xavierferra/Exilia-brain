# Character Management Guide

## Three Character Types

| Type | Location | Purpose |
|---|---|---|
| Player character | `characters/player/[name].md` | Primary — voice, appearance, full details |
| Party member (PC) | `characters/party/[name].md` | Other PCs in the group |
| Notable NPC | `characters/npcs/[name].md` | Significant NPCs the party encounters |

File naming: lowercase kebab-case — `mira-ashveil.md`, `the-grey-hand.md`

---

## Player Character Profile Format

This is the most important file in the project. The **Physical Appearance** section
powers all image prompts. The **Personality & Voice** section powers all session rewrites.

```markdown
# [Character Name]

**Player:** [player name]
**Race / Species:** [2024 edition terminology]
**Class / Level:** [class] [level]
**Background:** [background]

## Physical Appearance

[Detailed visual description — be as specific as possible. Cover:]
- Height and build (e.g., "tall and lean", "stocky, broad-shouldered")
- Approximate age appearance
- Skin tone
- Hair: color, length, texture, style
- Eye color and any notable features (e.g., heterochromia, unusual color)
- Distinctive markings (scars, tattoos, birthmarks, unusual traits)
- Typical outfit / armor: silhouette, materials, dominant colors, condition (worn, pristine, etc.)
- Weapons or items that are visually distinctive and commonly carried
- Anything else striking about their appearance

## Personality & Voice

[For session note rewriting. Be specific enough that Claude can maintain
a consistent voice across all sessions. Cover:]
- How they speak: formal or informal, dialect or accent, speech patterns, catchphrases
- Emotional disposition (calm, volatile, sardonic, earnest, guarded, etc.)
- What they value most, and what they fear
- How they relate to the other party members
- How they would narrate their own story:
  - POV: first person (recommended — reads like a journal)
  - Tense: past tense (recommended)
  - Style examples: "dry field-report style", "poetic and melancholy", "dark humor, self-deprecating", "earnest and idealistic"

## Abilities & Equipment

### Core Stats
- STR / DEX / CON / INT / WIS / CHA: [scores or modifiers as known]

### Notable Abilities
- [Class features, subclass features, feats — add as learned during play]

### Spells Known / Prepared
- [Add as discovered]

### Equipment
- [Weapons, armor, notable magic items — update as acquired]

## Backstory Summary

[Brief — only what's relevant to current play. Can expand over time.]

## Session Log
- Session [NNN]: [Level-ups, major events, relationship changes, notable achievements]
```

---

## Party Member / NPC Profile Format

```markdown
# [Character Name]

**Type:** [PC / NPC]
**Race / Species:** [if known]
**Class / Role:** [if known]
**Affiliation:** [if known]
**Status:** [Alive / Dead / Unknown / Allied / Hostile / Neutral]

## Physical Appearance

[Same level of detail as the player character appearance section, based on
what the party has observed. Include what is unknown if relevant.]

## Personality

[Key traits relevant to roleplay. How do they come across? What do they want?]

## Relationship to Party

[How the party knows this character. Current trust level. History together.]

## Session Log
- Session [NNN]: [Key interactions or revelations]
```

---

## Extracting Appearance from Images

When the user provides an image (character art, photo, token, reference picture):

1. Examine the image carefully and thoroughly.
2. Write a detailed textual description covering ALL fields in the Physical Appearance section.
3. Note which elements come from the image vs. stated separately by the user.
4. Add to or update the profile's Physical Appearance section with this description.
5. Flag any ambiguities: *e.g., "armor color is unclear in low-resolution image"*
6. **Do not store image files in the project.** Store only the derived text description.

This text description becomes the permanent source of truth — the user will not need
to provide the image again for future prompts.

## Updating Profiles

Character profiles should be updated:
- When the character levels up (add new abilities/spells)
- When equipment changes significantly
- When relationships with other characters develop
- When backstory is revealed during play
- Always add a line to the Session Log when updating
