# What Mods Can't Do

The game enforces these, whatever is in the mod.

| Mods can't... | What happens |
|---|---|
| **Contain code** | C# scripts, assemblies and runtime script files are rejected. Build from the game's components and the SDK's kits. |
| **Change progress** | Money, loadout, unlocks, mission state and saves are restored when the run ends. A mod's [Rules](Mod-Rules) change the loadout and difficulty for its run only. Only settings (volumes, controls, graphics) are kept. |
| **Use Steam progress** | Achievements and stats are off for the whole run. Leaderboards work only for time trials and drift events from the Workshop. |
| **Use the game's main systems** | The store, the hub, menus and achievement triggers belong to the main game. The validator calls these `GAME_ONLY`. A map that has them anyway is refused. |
| **Load other scenes** | A mission ends through its mission coordinator. |
| **Use the game's own levels, characters or art** | Apart from the game props, enemies, cars, animations and looks that come with the SDK. |
| **Use the game's soundtrack** | Use your own music. |
| **Change how the game looks** | Lighting and colour come from the game's stage looks. A mod can only add a fixed exposure and baked light strength ([Look and Lighting](Look-and-Lighting#exposure)). |

## Not in the SDK yet

* People who aren't enemies (bystanders, a contact) aren't in the [Cutscene Kit](Cutscene-Kit). Place your own
  humanoid model and animate it in the Timeline yourself.
* A mod is a wave mission, a time trial or a drift event. Not a time trial and a drift event at once.
