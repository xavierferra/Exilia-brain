# Image Prompt Generator Guide

## Purpose
Generate DALL-E (ChatGPT) natural-language prompts for campaign scenes,
character portraits, and event illustrations.

---

## Before Generating — Required Reads

Load only what's relevant to the scene:
- Characters present → read each character's Physical Appearance section
- Specific location → read `compendium/lore/places/[location].md`
- Scene is from a session → read `sessions/session-NNN/narrative.md` for context

---

## DALL-E Prompt Structure

```
[Art style / medium], [lighting and mood], [main subject description],
[secondary subjects or environment], [color palette or tone], [composition or framing].
```

Keep prompts under ~300 words. Concrete visual details work better than abstractions.
Avoid game-mechanical language and proper nouns DALL-E won't recognize.

---

## Art Style by Use Case

| Use case | Suggested style |
|---|---|
| Character portrait | `fantasy digital art, detailed painterly style` |
| Full party portrait | `group fantasy illustration, detailed character art` |
| Battle or action scene | `dynamic fantasy illustration, dramatic action lighting` |
| Atmospheric location | `fantasy environment concept art, painterly matte painting` |
| Quiet / emotional moment | `soft fantasy illustration, warm watercolor style` |
| Dark or tense moment | `dark fantasy art, chiaroscuro lighting, deep shadows` |
| Flashback or dream | `dreamlike fantasy illustration, soft diffused light, muted tones` |

---

## Building a Character Description for the Prompt

From the Physical Appearance section of the character profile, translate the stored
description into prompt-ready visual language. Be specific and concrete.

**Profile excerpt:**
> Tall, lean half-elf woman. Silver hair cropped short, violet eyes. Wears dark hooded
> leather armor. Carries a shortbow. Scar across left cheek.

**Prompt translation:**
> `...a tall lean half-elf woman with silver cropped hair and violet eyes, wearing dark
> hooded leather armor, a shortbow across her back, a faint scar crossing her left cheek...`

If a character's appearance isn't yet recorded in their profile, ask the user to describe
them (or provide an image), then update the profile first before generating the prompt.

---

## When the User Provides a Reference Image

1. Read the character's Physical Appearance section from their profile.
2. Include this phrase in the prompt: `inspired by the provided reference image, use for character likeness`
3. List the most important visual elements from the profile explicitly in the prompt.
4. Note at the end of your response: "Attach the reference image when submitting this prompt to ChatGPT."

---

## Full Prompt Examples

### Character Portrait

```
Fantasy digital art, detailed painterly style, soft studio lighting, a tall lean
half-elf woman with silver cropped hair and striking violet eyes, wearing dark hooded
leather armor with subtle wear and scuff marks, a shortbow visible over her shoulder,
a faint scar crossing her left cheek, neutral expression with guarded eyes, dark
background with soft atmospheric fog, three-quarter view portrait framing.
```

### Action Scene

```
Dynamic fantasy illustration, dramatic firelight and deep shadows, a half-elf woman
in dark hooded leather armor drawing a shortbow, silver cropped hair, violet eyes
narrowed in focus, standing in the burning doorway of a medieval inn, flames and
black smoke billowing behind her, two other adventurers visible in the background,
warm orange and deep crimson color palette, low-angle dynamic composition.
```

### Location

```
Fantasy environment concept art, painterly matte painting style, golden late-afternoon
light, a fortified medieval city perched on a clifftop overlooking a grey sea, stone
walls with moss and age, narrow winding streets visible below the gates, distant storm
clouds gathering on the horizon, muted earth tones with flashes of amber light, wide
establishing shot composition.
```

---

## Output Format

Deliver the prompt in a clearly marked code block so the user can copy-paste directly into ChatGPT. Optionally include a second variant with a different style.

```
**DALL-E Prompt:**
```
[prompt here — copy and paste this into ChatGPT]
```

**Variant (different style or framing):**
```
[alternative prompt]
```
```

---

## Session Scene Prompts

To generate a prompt for a specific session scene:
1. Ask the user which moment from the session they want illustrated (or suggest the most visually striking one from the narrative).
2. Read the relevant `sessions/session-NNN/narrative.md` for context and atmosphere.
3. Read the Physical Appearance section of each character present in the scene.
4. Build the prompt: characters + location or environment + action + mood + style.
5. Prioritize the most visually interesting element as the main subject.
