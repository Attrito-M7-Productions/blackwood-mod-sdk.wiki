# Race Kit: Time Trials

A time trial is a level with a road and a **Race Kit** track on it.
The game brings the car, the countdown, the timing, resets, the results screen, best times, the leaderboard and a
ghost to race. You build the track.

A mod is either a time trial or a [drift event](Race-Kit-Drift-Events), not both.

## Try it first: Demo Circuit

1. Make a new mod with **Blackwood Mod SDK > New Mod...**.
2. Click **Blackwood Mod SDK > Race Kit**.
3. Move the Scene view to an empty spot.
4. Click **Demo Circuit (flat ground + 4 gates)**.

It makes a flat 400 m pad and a 2-lap circuit at the Scene view centre. Build it in the [Mod Manager](Mod-Manager)
and race it in the game.

![The demo circuit in the Scene view](images/race-scene.png)

## Step by step

### 1. Make the level

* The road and everything around it, with colliders. The car drives on colliders.
* Put road and level geometry on the **Level** layer.
* Leave room: the car is about 2 x 5 m and fast.

### 2. Place the Car Start

1. Click **Blackwood Mod SDK > Race Kit**.
2. Move the Scene view to where the race starts.
3. Click **Place Car Start at the Scene view centre**.

![The Race Kit before anything is placed](images/race-kit-empty.png)

What you should see: a green box (the car) with an arrow (its nose).

4. Pick the **Car** (the game's cars).

To move it later: move the Scene view and click **Move to the Scene view centre**, or click **Select** and move it.

### 3. Make the track

1. Click **Create Track (finish line in front of the car)**.

It makes the track and its **finish line** 15 m in front of the car.

### 4. Add checkpoints

Add them along the route, in driving order.

1. Move the Scene view to the next spot on the route.
2. Click **Add Checkpoint at the Scene view centre (before the finish)**.
3. Repeat for every checkpoint.

New checkpoints go before the finish, so the finish stays last. Reorder with **Up** and **Down**. **X** removes one.

![The Race Kit with a track](images/race-kit.png)

About gates:

* Each checkpoint is a **gate** (the blue box). The car's centre has to go through it, driving forward (the arrow).
* Make it as wide as the road and a few metres deep: select it and set its **Size**.
* **Aim gates along the route** turns every gate to face the way the car comes through.
* **Put gates on the ground** drops the gates and the Car Start onto the road.
  A reset puts the car on the last gate it went through, so there has to be road under every gate.

### 5. Settings

| Setting | What it does |
|---|---|
| **Laps** | 1 for a point-to-point (sprint) track. 2 or more for a circuit. |
| **Countdown (s)** | The countdown before the start. |
| **Reset below (m)** | Falling this far below the track puts the car back on its last gate. |
| **Reset when flipped (s)** | A car on its roof this long is put back on its last gate. |
| **Ghost to race** | Whose ghost the player races (below). |

**On a circuit**, leave the finish line just in front of the car. The first pass at the start doesn't count. Every
lap ends when the car comes back through it.

### 6. Ghost to race

| Choice | Ghost |
|---|---|
| **Your Best** | The player's own best run (the default). |
| **Player Ahead** | The player one place above them on the track's Steam leaderboard. While they have no time yet, it's the number 1. A new best moves them up, so the next race is against the next player. |
| **Top Player** | The leaderboard's number 1. |

Leaderboard ghosts need Steam and a mod from the Workshop. Leaderboards are off for a mod you copied into the Mods
folder yourself. Then, or when that player's ghost can't be loaded, the player races their own best.

### 7. Build

1. Validate and build in the [Mod Manager](Mod-Manager).

The mod's category becomes **Time Trials** by itself.

## In the game

* The checkpoints are invisible. A marker shows the player the next one and how far it is.
  Add your own cones, arches or signs to make the route clear.
* The player's best time and ghost are kept per track. Moving or resizing a gate, or changing the laps, starts a fresh
  best.
* You can add a race intro and a finish cutscene: see [Cutscene Kit: race cutscenes](Cutscene-Kit#race-cutscenes).

## Checks

The `RACE_...` messages are on [Validator Messages](Validator-Messages#time-trials).
The most common: `RACE_GATE_AIR` (**Put gates on the ground**) and `RACE_GATE_FACING` (**Aim gates along the route**).
