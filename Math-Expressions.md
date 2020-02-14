*Available only in descriptions for Special Traits, Actions, Reactions, and Legendary Actions.*

<div align="center">
  <img src="https://github.com/Frumple/statblock5e-creator/blob/master/images/attack-action.png" />
</div>

**Five different types of math expressions are supported.** This table summarizes the usage of each:

| Type | Prefix | Usage | Example |
| ---- | ------ | ----- | ------- |
| **[Basic Math Expressions](#basic-math-expressions-)** | *(none)* | Add and subtract variables and integers | `[dex + prof + 1]`
| **[Modifier Expressions](#modifier-expressions-mod)** | `mod` | Prepends "+" plus sign for resulting positive numbers | `mod[dex + prof + 1]`
| **[Attack Expressions](#attack-expressions-atk)** | `atk` | Calculates attack roll modifiers | `atk[dex]`
| **[Damage Expressions](#damage-expressions-dmg)** | `dmg` |Calculates average damage for damage rolls | `dmg[1d10 + str]`
| **[Spell Save DC Expressions](#spell-save-dc-expressions-sdc)** | `sdc` | Calculates spell save DC | `sdc[wis]`

# Basic Math Expressions: `[...]`

Basic math expressions consist of a series of **operands** that can be added with **plus signs (+)** or subtracted with **minus signs (-)**, all within a pair of **square brackets []**.

Operands can be:
- **variables** (e.g. ability modifiers represented by `str`, `dex`, `int`, etc., and proficiency bonus represented by `prof`), or
- **integers** (e.g. 12, -3, or 0)

### Example

If the creature's strength modifier is **+5** and its proficiency bonus is **+2**:

    [str + prof - 3]

will be calculated as **5 + 2 - 3**, resulting in a final answer of **4**.

Note that whitespace between the operands and operators is optional, meaning that `[str+prof-3]` is a valid and equivalent math expression.

# Variables

Here are a list of variables that are currently supported in math expressions:

| Variable | Description | Note |
| -------- | ----------- | ---- |
| **`str`**  | Strength Modifier     |
| **`dex`**  | Dexterity Modifier    |
| **`con`**  | Constitution Modifier |
| **`int`**  | Intelligence Modifier |
| **`wis`**  | Wisdom Modifier       |
| **`cha`**  | Charisma Modifier     |
| **`fin`**  | Finesse Modifier      | For use in finesse weapons. Equal to strength or dexterity modifier, whichever is highest. |
| **`prof`** | Proficiency Bonus     |

# Modifier Expressions: `mod[...]`

One limitation of basic math expressions is that positive number results will appear without a positive sign (e.g. **5** instead of **+5**). The positive sign is needed to accurately show some modifiers, so to make it appear, simply add the prefix **`mod`** before the square brackets: **`mod[...]`**

### Example

Assuming again that the creature's strength modifier is **+5** and its proficiency bonus is **+2**:

    *Melee Weapon Attack:* mod[str + prof - 3] to hit

will appear as:

> _Melee Weapon Attack:_ +4 to hit

# Attack Expressions: `atk[...]`

Attack expressions are a useful shorthand for calculating attack roll modifiers. They must satisfy the following conditions:

* Begin with the prefix **`atk`** before the square brackets
* The first operand must be the ability modifier (usually **`str`** or **`dex`**) on which the attack is based on.

Attack expressions will automatically add the proficiency bonus to the ability modifier without requiring the `prof` variable to be added to the expression. Subsequent operands can then added or subtracted from the first operand.

### Example

Assuming again that the creature's strength modifier is **+5** and its proficiency bonus is **+2**:

    *Melee Weapon Attack:* atk[str - 3] to hit

is effectively equivalent to the previous modifier expression example and will also appear as:

> _Melee Weapon Attack:_ +4 to hit

# Damage Expressions: `dmg[...]`

Damage expressions calculate the average damage for a given damage roll. They must satisfy the following conditions:

* Begin with the prefix **`dmg`** before the square brackets
* The first operand must be a special dice operand (**`d8`**, **`2d6`**, etc.).

Subsequent operands can then be added or subtracted from the dice operand.

### Example

If the creature's dexterity modifier is **+3**, then:

    dmg[1d8 + dex + 2] slashing damage


will appear as:

> 9 (1d8 + 5) slashing damage

This is because since the average damage of 1d8 is 4.5 (rounded down to 4), then **4 + 3 + 2** equals **9** for the total average damage.

# Spell Save DC Expressions: `sdc[...]`

Spell save DC expressions are another useful shorthand. They must satisfy the following conditions:

* Begin with the prefix **`sdc`** before the square brackets
* The first operand must be the creature's spellcasting ability modifier (usually **`int`**, **`wis`**, or **`cha`**). 

These expressions calculate the spell save DC, which is equal to **8 + proficiency bonus + spellcasting ability modifier**. Subsequent operands can then be added or subtracted from the first operand.

### Example

If the creature's intelligence modifier is **+4** and its proficiency bonus is **+2**:

    sdc[int]

will be calculated as **8 + 4 + 2**, totalling to a final result of **14**.