# Testing in the Game

## Install and play

1. Close the game. (The game keeps its mod files open, so installing while it runs fails.)
2. In the [Mod Manager](Mod-Manager), select your mod in the **Mods** list.
3. Click **Build and install into game**.
4. Check the message: **Installed** names the folder the mod went into. It should be the game's Mods folder:
   `C:\Users\<you>\AppData\LocalLow\AttritoM7 Productions\Blackwood\Mods`
5. Start the game.
6. Open **Workshop Content** on the main menu.
7. Pick your mod's category and play it.

A cutscene you're working on: **Build Mod And Install Into Game** in the [Cutscene Kit](Cutscene-Kit) does steps 2-3
for the open scene.

Your built mod is also in `BuiltMods/<id>/` in your project folder, with a zip next to it.

## What to check in the game

* The level loads and looks lit (not black, not white).
* The player starts at the Player Start and can't leave the map.
* Enemies walk around props and take cover (not stuck at low cover, not standing still).
* Every wave starts and ends. The run ends (or repeats) after the last wave.
* Cutscenes play, and their enemies fight when they end.
* Sounds play and follow the volume sliders.
* Time trials: every gate counts, resets land on the road.

## A mod runs on its own

* A mod is played as a **separate run**. Money, progress, unlocks and saves don't carry over in either direction.
* Steam achievements and stats are off while it runs.
* Leaderboards (time trials, drift events) work only for mods from the Workshop, not for a mod you copied into the
  Mods folder yourself.

## Problems

**I don't see my changes in the game.**

* Check that you selected the right mod in the Mod Manager's list before you clicked the button. The message names the
  mod it installed.
* Check that **Game Mods folder** in the Mod Manager is the game's Mods folder (above).
* Check that you started the game **after** installing.

**My mod shows twice in the game.**
You have two mods with the same name: one installed by you and one from the Workshop, or two folders in the Mods folder.
Each mod's folder in the Mods folder is named after its **Mod Id**.

**The game shows my mod with a red !**
The game couldn't load it. Select it and click **Details** to see why.

**The install failed.**
Usually the game was still running. Close it and try again.

More: [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
