# Your First Hour

You'll open the example mod, check it, build it, and play it in the game.
Your own mods work the same way.

Do [Install](Install) first.

## 1. Open the example

1. Click **Blackwood Mod SDK > Import Example Mod (Wave Arena)**.

The example's level opens. It's a walled arena with cover blocks and a few of the game's props.

![The example level in the Scene view](images/scene-view.png)

Look at the **Hierarchy**:

![The example level in the Hierarchy](images/example-hierarchy.png)

| Object | What it is |
|---|---|
| `Level` | The arena: floor, walls and cover blocks. |
| `Encounters` | An empty folder object for your own encounter parts. |
| `Player Start` | Where the player appears. |
| `Wave Spawn Points` | Where enemies come in, out of the player's sight. |
| `Encounter_GlobalSetup` | The post library and hardpoint coordinator: where enemies can take cover. |
| `Mission`, `EncounterWaveCollection` | The mission and its waves, made by the [Wave Kit](Wave-Kit). |
| `Cover Volumes` | Where the player can take cover and vault or climb. See [Cover and Posts](Cover-and-Posts). |
| `Borders` | Invisible walls that keep the player in the map. |
| `Lighting` | The game's sun and moon, a stage look, the probes for the baked light, and an exposure setting. |
| `Sounds` | Empty: a place for your own sounds. See [Sound](Sound). |
| `Steam Audio` | The data for the game's echoes and reverb. |
| `Game Props` | The game's breakable props, an explosive, a throwable and a wall takedown. |

## 2. Check and build it

1. Click **Blackwood Mod SDK > Mod Manager**.
2. In the **Mods** list, click **Wave Arena (Example)**.
3. Click **Validate**.
   Messages appear under the buttons. There should be no errors (red).
4. Click **Build**.
   When it's done, a line under the buttons starts with **Built**.

![The Mod Manager with the example selected](images/mod-manager.png)

If a message comes up, the **?** next to it explains it. All messages are on [Validator Messages](Validator-Messages).

## 3. Put it into the game

The game loads mods from its **Mods folder**:
`C:\Users\<you>\AppData\LocalLow\AttritoM7 Productions\Blackwood\Mods`

You tell the Mod Manager where that is once.

1. In the Mod Manager, find **Game Mods folder** and click **...** next to it.
2. In the folder picker, click the address bar, type `%USERPROFILE%\AppData\LocalLow` and press Enter.
   (`AppData` is hidden in File Explorer, so typing it is the easy way.)
3. Open **AttritoM7 Productions**, then **Blackwood**.
4. Select the **Mods** folder. If there is no Mods folder, make one there first.
5. Close the game if it's running.
6. Check that **Wave Arena (Example)** is still selected in the Mods list.
7. Click **Build and install into game**.

What you should see: a message that says **Installed**, with the folder it went into. The Console says the same.

If it says the install failed, read the reason. Usually the game was still running.

Every Unity project on this PC uses the same Mods folder setting, so you only do steps 1-4 once.

## 4. Play it

1. Start Blackwood.
2. On the main menu, open **Workshop Content**.
3. Pick **Wave Based Missions**.
4. Play *Wave Arena*.

## That's the loop

**Change something, Build and install into game, start the game.**

Your own mod works the same way. Next: [Mod Manager](Mod-Manager) to make your own.
