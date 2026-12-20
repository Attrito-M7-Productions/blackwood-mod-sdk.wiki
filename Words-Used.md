# Words Used

Unity has its own names for its windows. These are the ones this wiki uses.

| Word | What it is |
|---|---|
| **Scene** | One level. It's saved as a `.unity` file. |
| **Scene view** | The big 3D view where you look around the level and move things. Hold the right mouse button and use W A S D to fly. Scroll to move closer. |
| **Game view** | The tab next to the Scene view. It shows what a camera sees. |
| **Hierarchy** | The list of everything in the open scene (usually on the left). Click a name there to select it. |
| **Inspector** | The panel with the selected object's settings (usually on the right). |
| **Project window** | Your files (usually at the bottom). |
| **Console** | Unity's message list: **Window > General > Console**. The SDK writes what it did there. |
| **Game object** | Anything in the Hierarchy: a wall, a light, a camera. |
| **Layer** | A setting on every game object. The game uses it to decide what is solid, what bullets hit and what enemies see. Solid level geometry goes on the **Level** layer. |
| **Timeline window** | **Window > Sequencing > Timeline**. Shows a cutscene's tracks and clips over time. |
| **Mod definition** | The file with your mod's name, id and version (`<id>.moddef.asset`). |
| **Validate** | Check the mod for problems. |
| **Build** | Turn the mod into files the game can load. |
| **Install** | Copy those files into the game's Mods folder. |
| **Mods folder** | Where the game loads mods from: `C:\Users\<you>\AppData\LocalLow\AttritoM7 Productions\Blackwood\Mods`. |
| **NavMesh** | The map of where enemies can walk. See [NavMesh](NavMesh). |
| **Stage look** | One of the game's lighting and colour setups. See [Look and Lighting](Look-and-Lighting). |

## The two SDK menus

* **Blackwood Mod SDK** (at the top of Unity): the windows and tools.
  New Mod, Mod Manager, Wave Kit, Cutscene Kit, Race Kit, Game Prefabs, Mod Rules, Lighting, Sound, NavMesh,
  Optimize Level, Set Up Project, Import Example Mod, Creator Guide.
* **GameObject > Blackwood Mod SDK** (also when you right-click in the Hierarchy): things you place in the scene.
  Player Start, Wave Spawn Point, Border Wall, cover, posts, lights, sounds, weapon pickups, cutscenes.
