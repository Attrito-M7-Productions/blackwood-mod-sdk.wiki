# Building a Level

A level is your mod's scene: `Assets/Mods/<id>/Scenes/<id>_main.unity`.
[New Mod...](Mod-Manager#make-a-new-mod) makes it for you.

## The rules for level geometry

* Put floors, walls and solid props on the **Level** layer.
  Anything on *Default* can be walked on, but enemies see through it and the player can't take cover on it.
* Give them **solid colliders** (Box, Mesh). The player, the car and the enemies all stand on colliders.
* Use **HDRP materials** (`HDRP/Lit` or another HDRP shader). Other shaders show pink in the game.
* Don't use pure white untextured materials. Use a grey Base Color (0.3-0.6) or a texture.
* Keep everything inside `Assets/Mods/<id>/`.

## Place the basics

All of these are in **GameObject > Blackwood Mod SDK** (or right-click in the Hierarchy).

| Item | What it is |
|---|---|
| **Player Start** | Where the player appears. One per level. |
| **Wave Spawn Point** | Where enemies come in. Put them where the player can't see them from the start. |
| **Border Wall** | An invisible wall that blocks the player but not bullets, sight or the camera. Put one wherever the player could leave the map. |
| **Fake Interior Box** | A box that shows rooms behind its windows, for buildings the player never enters. |

To place one:

1. Move the Scene view to where you want it.
2. Click **GameObject > Blackwood Mod SDK > Player Start** (or another item).
3. Move and turn it with the move and rotate tools.

## Game props

The SDK can place the game's own props: destructibles, explosives, throwables and environmental takedowns.

1. Click **Blackwood Mod SDK > Game Prefabs**.
2. Pick a tab: **Destructibles**, **Throwables** or **Takedowns**.
3. Type in **Search** to find one.
4. Move the Scene view to where you want it.
5. Click **Place** next to the prop.

![Game Prefabs](images/game-prefabs.png)

What you should see: a look-alike of the real prop (its shape and colours) inside a faint outline of the space it takes.
The game swaps in the real prop when the mod loads.

![Game props in the Scene view](images/game-props-scene.png)

Good to know:

* Place solid props **before** you bake the [NavMesh](NavMesh), so enemies walk around them.
* A **wall takedown** has no model of its own: it shows as a box. It needs a wall on the Level layer 1.02 m behind its
  anchor, where its box shows. The validator checks this (`TAKEDOWN_WALL`).
* Props marked *has missing scripts in the game* behave as they do in the game's own levels.
* Scenes made with an older SDK get the look-alike models when you open them. Save the scene to keep them.

## Weapon pickups

See [Wave Kit: weapon pickups](Wave-Kit#weapon-pickups).

## Fake interiors

For buildings the player can see but never enters.

1. Click **GameObject > Blackwood Mod SDK > Fake Interior Box**.
2. Move and scale the box to fit the building.

Or, for boxes you already have:

1. Select them.
2. Click **Blackwood Mod SDK > Create > Fake Interiors On Selected**.

Each side is split into rooms with depth, at one draw call per box.
Room size and brightness are on the two materials in `Assets/BlackwoodModSdk/Interiors` (Shops and Homes).

## Big imported levels: Optimize Level

Imported environments (city packs, kitbashed streets) often come as thousands of small pieces, each with its own
collider. The game runs slowly however small each piece is.

Do this after the NavMesh and the Player Start are in:

1. Click **Blackwood Mod SDK > Optimize Level...**.
2. Read the top line: how many renderers, mesh colliders and triangles the scene has.
3. Under **1. Remove hidden**, click **Remove Hidden**.
   It deletes pieces no player can see from anywhere they can walk.
4. Under **2. Merge**, click **Merge**.
   It makes one renderer per material per grid cell, and one collider per cell.
5. Bake the [NavMesh](NavMesh) again, then the [lighting and Steam Audio](Look-and-Lighting).

![Optimize Level](images/optimize-level.png)

Good to know:

* Only plain level geometry is touched. Game components, the kits' objects, rigidbodies and triggers stay as they are.
* Each step is one undo. For a scene with over 3000 objects, a copy of the scene is saved first instead.
* **Look from every (m)**: how far apart the spots are that it looks from.
* **Also small details under (m)** / **farther than (m)**: small pieces that are only seen from far away are removed too.
* **Cell size (m)**: the size of the merge grid.
* The validator warns from about 4000 renderers (`PERF_RENDERERS`) or 3000 mesh colliders (`PERF_COLLIDERS`).

## Next

* [Cover and Posts](Cover-and-Posts)
* [NavMesh](NavMesh)
* [Wave Kit](Wave-Kit)
