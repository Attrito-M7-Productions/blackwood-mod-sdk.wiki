# Wave Kit

The Wave Kit makes a wave mission: enemies come in waves, and the run ends when the last wave is cleared (or never,
with an endless last wave).

Open it with **Blackwood Mod SDK > Wave Kit**. Your mod's level scene must be open.

## Before you start

You need:

1. A level with floors and walls on the Level layer. See [Building a Level](Building-a-Level).
2. A baked [NavMesh](NavMesh).

The Wave Kit can place the Player Start and spawn points for you (below).

## A new mod in the Wave Kit

![The Wave Kit for a new mod](images/wave-kit-new.png)

A new mod starts with two enemy types (Pistol, Rifle) and five waves, the last one endless. Change them to what you want.

## Step by step

### 1. Pick the mod

* **Mod** shows the mod of the open scene. If it's empty, pick your mod definition.
* **Reset** puts the kit back to the defaults.

### 2. Enemy types

Each row is one kind of enemy:

1. Type a name for it (it's the column name in the waves table).
2. Pick the enemy (**Default Enemy** is the game's).
3. Pick its weapon.
4. Pick a melee item, or **(none)**.

* **Add enemy type** adds a row.
* **-** removes a row.

### 3. Waves

Each row is one wave. Each column is one enemy type.

1. Type how many of each type come in each wave.
2. **Total** shows the wave's total.
3. **Add wave** adds a wave. **-** removes one.

If the level has [level music](Sound#level-music), a **Music** column picks the music stage each wave starts.
*(keep)* leaves the current one playing.

### 4. Actions (optional)

**Actions** on a wave's row set what happens to the player when that wave starts:

| Action | What it does |
|---|---|
| **Give weapon** | Gives a gun. Tick **in hand** to put it in their hands, or leave it holstered. It replaces the gun in that slot; a player already carrying it keeps theirs. |
| **Give melee** | Gives a melee item. |
| **Refill ammo** | Fills their ammo. |
| **Heal to** | Sets their health (instead of the kit's top-up). |
| **Set armor** | Sets their armor. |

A wave with actions shows **Actions \***. For an endless last wave, **Also on every repeat** runs them again each round.

![The Wave Kit with wave 2's actions open and an endless last wave](images/wave-kit.png)

### 5. Options

| Option | What it does |
|---|---|
| **Last wave repeats** | Makes the run endless: every time the last wave is cleared it starts again and the round counts up. Off: clearing the last wave ends the run. |
| **Extra enemies per repeat** | How many more enemies each round. They are copies of that wave's own enemies, so the mix stays the same. |
| **Grows up to (enemies)** | The most enemies the endless wave grows to. |
| **Tougher per repeat (%)** | Enemies take a little less damage each round. |
| **Toughest (damage taken %)** | The limit for **Tougher per repeat**. |
| **Enemies push harder each repeat** | Turns on flanking for the endless wave. When the group loses sight of the player, enemies circle round behind them, a little sooner and closer every round. Every 2 rounds one more enemy attacks and one fewer camps at a far post. |
| **Health top-up between waves** | Health given back when each wave after the first starts. 0 = off. |
| **Hide spawns from the player** | Spawn points the player can see, or that are too close, wait until the player can't see them. The enemy count stays the same. |
| **Too close distance (m)** | What "too close" means for **Hide spawns from the player**. |

The line under the options says how the endless wave grows, for example *7 enemies, then +2 a round: 20 by repeat 7*.
The steps and limits are on the wave's **BW Wave Escalation** component after you generate.

Dying always starts the run over from wave 1.

### 6. Scene

| Row | Button |
|---|---|
| **Player Start** | **Create** places one at the Scene view centre. **Select** selects it when there is one. |
| **Spawn points** | **Add** places a Wave Spawn Point at the Scene view centre. |
| **Level music** | **Add** adds level music (optional). See [Sound](Sound#level-music). |

Enemies are spread over the spawn points in turn. Put them where the player can't see them from the start.

### 7. Generate

1. Click **Generate waves** (it says **Regenerate waves** when the waves already exist).

What you should see: `Mission`, `EncounterWaveCollection` and `Encounter_GlobalSetup` in the Hierarchy.
The kit builds the mission and its waves, and fits the hardpoint zone over all posts.
Posts, hardpoints, spawn points and the Player Start are kept when you regenerate.

Click **Regenerate waves** again after every change in the kit: the scene only changes when you generate.

### 8. Cover, lighting, sound

* [Cover and Posts](Cover-and-Posts): **Fit Cover To Selected Props**.
* [Look and Lighting](Look-and-Lighting): a stage look and a bake.
* [Sound](Sound).

Then validate, build and install in the [Mod Manager](Mod-Manager).

## The kit's checks

The kit checks your waves against the game's limits while you edit. For example, it warns when a wave (or the grown
endless wave) needs more of one gun than the game has. The validator checks the same:

| Message | What to do |
|---|---|
| `POOL_WEAPON_CAP`, `POOL_MELEE_CAP` | A wave puts more of one weapon or melee item in enemies' hands than the game can. Mix weapons or split the wave. |
| `POOL_PREWARM` | A wave needs more enemies than the game keeps ready, which can hitch mid-fight. Fine for a few. |
| `POOL_CARRYOVER` | Bodies from the previous wave stay for a while, so counts can run higher. |

## Weapon pickups

A weapon pickup drops one of the game's guns on the floor, with a full magazine.

1. Move the Scene view to where you want the gun.
2. Click **GameObject > Blackwood Mod SDK > Weapon Pickup**.
3. Pick the gun.

In the editor it shows as an orange outline with the gun's name. The game drops the gun there once the level has loaded.

* **Drop it when a wave starts:** put the pickup inside that wave's object (under `EncounterWaveCollection`).
* **Change the gun:** select pickups, then **Blackwood Mod SDK > Create > Set Weapon of Selected Pickups...**.
* Each pickup uses one of that gun's slots in the game's weapon pool for the whole run, the same pool the enemies' guns
  come from (`PICKUP_WEAPON_CAP`).
* Pickups can't carry attachments. To hand out a fitted gun, set it in the starting loadout in [Mod Rules](Mod-Rules).

## Cutscenes before waves

A wave can start with a cutscene, with that wave's enemies walking in. See [Cutscene Kit](Cutscene-Kit).
After you change the waves, before-wave cutscenes update by themselves.
