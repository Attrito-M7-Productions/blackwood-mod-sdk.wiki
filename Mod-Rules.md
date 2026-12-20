# Mod Rules

Mod Rules set what your mod changes in the game for its run: the difficulty, the player's health and moves, damage,
and the starting weapons and ammo.

The player's own weapons, ammo and difficulty come back when the run ends. Nothing here touches their save.

## Open it

* **Blackwood Mod SDK > Mod Rules**, or
* **Rules** in the [Mod Manager](Mod-Manager).

Check that **Mod** at the top is your mod definition.

![Mod Rules with a set loadout and ammo](images/mod-rules.png)

**Rules take effect when you build.** Build and install again after a change.

## Difficulty

| Choice | What it does |
|---|---|
| **Player's choice** | The player picks, as usual. |
| **Locked: Easy / Medium / Hard / Very Hard** | The run always uses that difficulty. The difficulty in the pause menu's settings is greyed out. |

## Player

| Setting | What it does |
|---|---|
| **Starting health** | Tick it to set health at the start (1-100). Unticked: *Game's*. |
| **Starting armor** | Tick it to set armor at the start (0-200). Unticked: *Game's*. |
| **Health regeneration** | *Game default*: health comes back after a few seconds without damage, up to the next quarter. *Off*: no health comes back. |
| **Allowed moves** | Untick moves the player can't use in your mod: **Sprint**, **Cover**, **Parkour (vault, climb)**, **Dive**, **Roll**, **Weapon throw**. |

A mod can only switch moves off. The game still locks them where it always does (cutscenes).

## Combat

| Setting | What it does |
|---|---|
| **Damage to player** | How hard enemies hit the player. 0.25x to 4x. 1 = the game's. |
| **Damage to enemies** | How hard enemies get hit. 0.25x to 4x. 1 = the game's. |

Takedowns, grapples and cutscene kills always kill, whatever the setting.

## Starting loadout

**Loadout**:

* **Player's own** (default): the weapons the player equipped in the game, like the game's missions.
* **Set by this mod**: you pick them.

With **Set by this mod**:

| Setting | What to pick |
|---|---|
| **Primary** | A rifle or shotgun, *Player's own*, or *None*. |
| **Secondary** | A pistol, *Player's own*, or *None*. |
| **Attachments** | Under a picked gun. For each slot (sight, muzzle, barrel, foregrip, stock, magazine, rails): *Weapon's default*, *None*, or any attachment that fits that gun there. |
| **Melee** | A melee item, or *None*. |
| **In hand at start** | Which weapon the player holds at the start. |
| **Ammo** | See below. |

Only weapons that fit a slot are listed. A setup that would leave a gun unable to fire falls back to its defaults in
the game.

What you leave unset:

* A slot on *Player's own* gets the gun the player equipped, with their own attachments.
* Attachments you don't change are **the gun's defaults**, not the player's build of that gun, so your map plays the
  same for everyone.
* No melee item picked = none (the game's missions don't hand one out either).
* **In hand at start** defaults to the secondary, as in the game's missions.

## Ammo

Ammo shows when **Loadout** is **Set by this mod**.

| Choice | What it does |
|---|---|
| **Game default** | The game's normal starting ammo (never the player's own ammo boxes). |
| **Set amount** | Reserve rounds per weapon (**Primary reserve**, **Secondary reserve**), on top of the loaded magazine. The kit shows about how many magazines that is. Weapons sharing an ammo type share the total. Capped at what the player can carry. |
| **Infinite** | Reloads never run out. |

## Checks

The bottom of the window shows problems as you edit. *No problems. Build the mod to apply the rules.* means it's fine.

The `RULES_...` messages are on [Validator Messages](Validator-Messages#rules).
