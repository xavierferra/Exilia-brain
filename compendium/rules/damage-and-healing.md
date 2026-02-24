# Damage, Healing & Death

*D&D 5e 2024 — Chapter 1 & Appendix C*

---

## Hit Points

- Represent durability and will to live
- Current HP can go from 0 to your HP maximum
- HP loss has **no effect on your capabilities** until you reach 0
- **Bloodied:** You are Bloodied while at half your HP maximum or fewer. No game effect on its own, but some features trigger on it.

---

## Damage Rolls

Roll the dice specified by the weapon or spell, add the relevant ability modifier (same as attack roll), deal the total.

**Minimum damage is 0** — never negative.

### Damage Types

Acid, Bludgeoning, Cold, Fire, Force, Lightning, Necrotic, Piercing, Poison, Psychic, Radiant, Slashing, Thunder.

Types have no rules of their own — they matter for Resistance, Vulnerability, and Immunity.

### Critical Hits

On a natural 20 attack roll: **roll all damage dice twice**, add together, then add modifiers.
- Example: Dagger normally deals 1d4 → on a Crit, roll 2d4 + modifier
- Extra dice from features (like Sneak Attack) are also rolled twice

---

## Resistance, Vulnerability & Immunity

- **Resistance:** damage of that type is **halved** (round down)
- **Vulnerability:** damage of that type is **doubled**
- **Immunity:** no damage of that type at all; also applies to conditions
- Multiple instances of the same Resistance/Vulnerability count as only one

**Order of application:** bonuses/penalties first → Resistance second → Vulnerability third

---

## Saving Throws & Damage

- **Multiple targets, one source (e.g., Fireball):** roll damage once, apply to all
- **Half damage on save:** many effects deal half damage on a successful save (round down)

---

## Temporary Hit Points

A buffer against real HP loss:
- Lose Temp HP first; leftover damage carries to real HP
- Temp HP don't stack — if you receive new ones, choose which set to keep
- Temp HP can't be restored by healing
- Lost at the end of a Long Rest (or when depleted)
- Receiving Temp HP at 0 HP does **not** restore consciousness — only real healing can

---

## Dropping to 0 Hit Points

### Instant Death

- **Monster death:** a monster dies instantly at 0 HP (DM may override)
- **HP maximum reaches 0:** immediate death
- **Massive damage:** if damage reduces you to 0 and the remaining damage ≥ your HP maximum, you die instantly
  - Example: 12 max HP, 6 current HP, take 18 damage → 12 leftover ≥ 12 max = instant death

### Falling Unconscious

If you reach 0 HP and don't die instantly: you have the **Unconscious condition** and must make **Death Saving Throws** each turn.

---

## Death Saving Throws

At the start of each turn with 0 HP, roll d20 (no modifiers):
- **10 or higher:** success
- **9 or lower:** failure
- **3 successes:** you become Stable
- **3 failures:** you die

Successes and failures tracked separately; reset when you regain any HP or become Stable.

**Special rolls:**
- **Natural 1:** counts as **2 failures**
- **Natural 20:** you immediately regain **1 HP**

**Taking damage at 0 HP:** 1 Death Save failure (or 2 on a Critical Hit). If damage ≥ HP maximum, you die.

---

## Stabilizing

Using the **Help action**: DC 10 Wisdom (Medicine) check → creature becomes Stable.

**Stable creature:**
- No longer makes Death Saves
- Still Unconscious
- If takes damage again: no longer Stable, resumes Death Saves
- If not healed: regains 1 HP after 1d4 hours

---

## Knocking Out Instead of Killing

When you would reduce a creature to 0 HP with a melee attack, you can **choose to knock it out instead**:
- Reduce to 1 HP → creature has the Unconscious condition and starts a Short Rest
- Condition ends when it regains HP or someone makes a successful DC 10 Wisdom (Medicine) check

---

## Healing

When you receive healing, add restored HP to current HP. **Cannot exceed HP maximum** (excess is lost).

Sources: magic (spells, potions), Short Rest (Hit Dice), Long Rest.

---

## Resting

- **Short Rest:** 1+ hours of downtime. Spend Hit Dice (roll Hit Die + CON mod, regain that much HP). Some features recharge on Short Rest.
- **Long Rest:** 8 hours (6+ hours sleep, 2 hours light activity). Regain all HP. Regain half your Hit Dice (round down, minimum 1). Most features recharge. Must wait 16 hours before another Long Rest.
