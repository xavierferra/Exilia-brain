# Session Notes Rewriter Guide

## Purpose
Transform raw session notes (bullet points, fragments, out-of-character shorthand)
into polished narrative prose written entirely in the player character's voice.

---

## Required Reads Before Writing

1. `characters/player/[character-name].md`
   - **Personality & Voice section** — defines narrative style, tone, and POV
   - **Physical Appearance section** — for self-description if the character observes themselves
2. `sessions/session-NNN/raw-notes.md` — the raw material to rewrite
3. Previous session's `sessions/session-[NNN-1]/narrative.md` — for continuity of voice (skim only)

If the player character profile doesn't have a Personality & Voice section yet,
ask the user to fill it in before proceeding — or ask them to describe their character's voice now and add it to the profile as part of this task.

---

## The Rewrite Process

### Step 1 — Determine narrative style
From the Voice section:
- **POV**: First person unless otherwise specified ("I drew my sword" not "she drew her sword")
- **Tense**: Past tense unless otherwise specified (journal style)
- **Tone**: Match the character's personality exactly

### Step 2 — Order the events
Raw notes are often non-linear. Before writing, identify:
- The narrative arc: what happened, in what order?
- The emotional high points: where was the character most affected?
- The significant dialogue or interactions worth preserving

### Step 3 — Write the narrative

**Rules for in-character writing:**
- The character only knows what they personally witnessed or were told
- Interpret events through the character's personality, values, and fears — not neutrally
- Game mechanics are invisible: no "I rolled a 17", no "the DM said", no hit points or spell slots
- Describe combat as visceral experience, not tactical notation ("the blade bit into his shoulder" not "I dealt 12 piercing damage")
- NPCs are seen through the character's eyes — their perception of them, not an objective description
- Include sensory detail where it enriches the scene: sound, smell, temperature, texture
- The character's internal monologue is appropriate — what are they thinking or feeling?

### Step 4 — Handle gaps
If raw notes are fragmentary or unclear:
- Ask the user to clarify significant events before writing, **OR**
- Write what is clear and mark gaps inline: `*[unclear — ask player to fill in]*`
- Never invent significant plot events that aren't mentioned in the raw notes

---

## Output Format

Save to `sessions/session-NNN/narrative.md`.

```markdown
# Session [NNN] — [Optional evocative title]

*[Date of session if known — or omit]*

[Narrative prose. No headers needed unless the session had clearly distinct acts.
3–8 paragraphs is typical for a 4-hour session.
Each paragraph should carry the narrative forward.]
```

---

## Example — Voice Translation

**Raw notes (out-of-character):**
> - entered burning inn
> - found body of innkeeper, gnome, old
> - fought 3 cultists in robes
> - Aldric nearly died (2 hp)
> - found strange symbol carved on wall

**Character voice: "sardonic ex-soldier, dry humor, first person, past tense":**

> The inn was already burning when we arrived. Not our most auspicious entrance.
>
> The innkeeper was inside — had been, anyway. An old gnome, small enough that I almost stepped over him in the smoke. I filed away the guilt for later. There were three cultists still standing, which meant there was work to do first.
>
> They wore robes. Cultists always wear robes. I've never understood the appeal. The fight was brief and unpleasant, and at one point Aldric was very nearly a cautionary tale — I heard him go down and my stomach dropped before he found his feet again. He'd be insufferable about it later. He always is.
>
> On the wall above the body, someone had carved a symbol. I didn't recognize it. That bothered me more than the cultists had.

---

## After Writing

- Save the file to `sessions/session-NNN/narrative.md`
- Suggest updating the session log in relevant character profiles if major events occurred
- Suggest git commit: `"Session NNN: add in-character narrative"`

---

## Key Points Recap

After saving the narrative, always produce a **super-synthetic recap** of the session.

Save it to `sessions/session-NNN/recap.md` and also display it directly in chat so the player sees it immediately.

### What to include (only if it occurred in this session)

- **NPCs conocidos** — name, who they are, one key fact
- **Información nueva** — plot reveals, lore learned, secrets uncovered
- **Decisiones tomadas** — choices the party made that will have consequences
- **Hilos abiertos** — things left unresolved, pending, or to follow up
- **Recompensas / objetos** — gold, items, favors owed
- **Estado actual** — where the party is and what comes next

### Format

```markdown
# Recap — Sesión NNN (DD/MM)

## NPCs conocidos
- **Nombre** — rol; hecho clave

## Información nueva
- bullet conciso

## Decisiones tomadas
- bullet conciso

## Hilos abiertos
- bullet conciso

## Recompensas
- bullet conciso

## Dónde estamos
One sentence: location and immediate next step.
```

### Rules for the recap

- Maximum 15 bullets total across all sections. Cut ruthlessly.
- Omit any section that has nothing to add.
- No narrative prose — only facts the player needs to remember.
- Write in Spanish to match the campaign language.
