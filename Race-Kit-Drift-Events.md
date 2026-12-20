# Race Kit: Drift Events

A drift event is a timed score attack in the game's car, using the scoring of the game's own Parking Lot challenge.

* Drifts, burnouts, high speed, 180 spins and J-turns score points.
* Points build into a chain with a multiplier. The chain is added to the score a moment after the player stops scoring.
* A hard crash loses the chain.
* Doing the same thing in the same spot over and over is worth less and less, so players have to use the whole area.

The game brings the car, the countdown, the scoring, resets, the results screen, best scores and the leaderboard.
You build the area.

A mod is either a drift event or a [time trial](Race-Kit-Time-Trials), not both.

Drift events need a game version with drift events. An older game lists the mod but has no drift scoring.

## Step by step

### 1. Make the level

* Somewhere with room to slide a car: a car park, an empty lot, a wide road, an industrial yard.
* Give it colliders and put it on the **Level** layer.
* Walls, pillars and parked cars make it interesting, but hitting them hard counts as a crash.

### 2. Place the Car Start

1. Click **Blackwood Mod SDK > Race Kit**.
2. Move the Scene view to where the event begins.
3. Click **Place Car Start at the Scene view centre**.
4. Pick the **Car**.

### 3. Make the drift event

1. Under **Drift event**, click **Create Drift Event**.

![The Race Kit with a drift event](images/race-kit-drift.png)

2. Set:

| Setting | What it does |
|---|---|
| **Length (s)** | How long the event lasts. The game's own challenge is 180 (3 minutes). |
| **Bronze score**, **Silver score**, **Gold score** | The points for each medal, lowest first. |
| **Crashes allowed** | Hard crashes before the run fails. 0 means crashes never end the run. |
| **Countdown (s)** | The countdown before the start. |
| **Reset below (m)** | Falling this far puts the car back at the start. |
| **Reset when flipped (s)** | A car on its roof this long is put back at the start. |

**Delete Drift Event** removes it.

### 4. Build

1. Validate and build in the [Mod Manager](Mod-Manager).

The mod's category becomes **Drift Events** by itself.

## Picking the medal targets

1. Build, install and play your event a few times.
2. A good run of yours is about **silver**.
3. **Gold** should take real practice.

## In the game

* The player sees a drift HUD: time, best, score, multiplier, medal targets and the live chain by the car.
* The player's best score and the leaderboard are kept per event. Changing the length, the crashes allowed or the car
  starts a fresh one. Changing the medal targets doesn't.

## Checks

| Message | What to do |
|---|---|
| `DRIFT_NO_START` | There's a drift event but no Car Start. Place one in the Race Kit. |
| `DRIFT_DURATION` | The event is shorter than 10 seconds, or very long. Set its **Length**. |
| `DRIFT_MEDALS` | The medal targets must go up from bronze to gold. A bronze of 0 gives every run a medal. |
| `DRIFT_CRASHES` | Crashes allowed can't be negative. 0 means no limit. |
| `DRIFT_AND_TRACK` | The scene has a time trial track too. The track wins: delete one of them. |
| `DRIFT_MULTI` | More than one drift event: the game uses the first. |
