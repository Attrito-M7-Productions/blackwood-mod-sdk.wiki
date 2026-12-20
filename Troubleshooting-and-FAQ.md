# Troubleshooting and FAQ

First, click **Validate** in the [Mod Manager](Mod-Manager) and read the messages.
Every message is on [Validator Messages](Validator-Messages).

## In Unity

**There's no Blackwood Mod SDK menu.**
The package didn't install. Open **Window > Package Manager** and check that *Blackwood Mod SDK* is listed. Check the
Console for errors. Check the project is on Unity **6000.5.3f1**.

**Unity says the package is unsigned / Missing Signature.**
Close the message. The package comes from us, not from the Asset Store.

**I updated the SDK and things look wrong.**
Run **Blackwood Mod SDK > Set Up Project (Layers, Tags, HDRP)** again after every update.

**The Wave Kit or Race Kit says the stub assembly is missing something.**
Update the SDK, then run **Set Up Project**. A C# script in your project can also hide the SDK's game components
(`STUB_MISSING`, `RUNTIME_SCRIPTS`): delete it.

**Stage Look... shows "No game looks: run Set Up Project".**
Run **Blackwood Mod SDK > Set Up Project (Layers, Tags, HDRP)**.

## In the game

**Everything is pink.**
The project wasn't on the game's HDRP settings when you built. Run **Set Up Project** and build again.

**Objects are on the wrong layer** (the player falls through, enemies see through walls).
Run **Set Up Project** and build again. Layers are stored by number.

**Enemies walk through props, get stuck at low cover, or stand still.**
**NavMesh > Set Up and Bake** after placing solid props. Check the NavMesh and cover warnings.
If enemies stand at their spawns, check for `POSTS_MISSING`: **Create > Refresh Post Library**.

**The level is too dark or flat.**
Bake the lighting and pick a stage look. If the shade is nearly black after a bake, bake again with **Bake Lighting**
(it sets the sky the bake uses).

**An outdoor level is washed out white and skin looks orange.**
Full sun is past the game's automatic exposure: **Lighting > Exposure...**, about EV 14.5.

**The game runs slowly in my level.**
Too many separate objects: **Optimize Level...** (see the `PERF_` warnings).

**I built and installed but the game shows the old version, or nothing.**
See [Testing in the Game](Testing-in-the-Game#problems). Usually the wrong mod was selected, the Mods folder isn't the
game's, or the game was running.

**A cutscene doesn't play, or ends before the enemies arrive.**
Click **Build** in the Cutscene Kit, then **Build Mod And Install Into Game**. Check the **Length** warning: a
cutscene is only as long as its shots.

**The game says the mod was made for an older version.**
See [Publishing: When the game updates](Publishing-to-the-Workshop#when-the-game-updates).

## Publishing

**Publishing says Steam isn't running, or the account doesn't own the game.**
Start Steam with the account that owns Blackwood and try again.

**Nobody else can see my item.**
Accept the Steam Workshop agreement, and set the item to Public on its page.

## FAQ

**Which Unity version?**
Exactly **6000.5.3f1**. Mods built with any other version don't load.

**Can I use assets from the Unity Asset Store?**
Yes, models, materials, textures and sounds, if their license allows it. Not scripts: mods can't contain code. Use HDRP
materials.

**Can I use Mixamo animations?**
Yes, for cutscenes. Set the model's **Rig > Animation Type** to **Humanoid** first.

**Can my mod change the player's weapons?**
For its own run, yes: [Mod Rules](Mod-Rules). The player's own loadout comes back when the run ends.

**Where are my built files?**
`BuiltMods/<id>/` in your project folder, with a zip next to it.

**What does the game read from a mod?**
The file format is described in
[mod-format.md](https://github.com/Attrito-M7-Productions/blackwood-mod-sdk/blob/main/Documentation~/mod-format.md).
