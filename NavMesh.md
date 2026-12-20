# NavMesh

The NavMesh is the map of where enemies can walk. Without it they stand still.

## Bake it

1. Open your level scene.
2. Click **Blackwood Mod SDK > NavMesh > Set Up and Bake**.

What it does:

1. Adds a *NavMesh Surface* if there is none.
2. Sets it up like the game's levels: it reads colliders, and the layers enemies collide with.
3. Keeps the NavMesh off cover volumes.
4. Bakes, and saves the NavMesh next to the scene.
5. Moves cover posts that ended up off the NavMesh back onto it, or removes them when there's no walkable ground near.
6. Checks that every spawn point can reach the Player Start.

The Console lists what it did.

## When to bake again

Run **Set Up and Bake** again whenever:

* you change the level's floors or walls,
* you place, move or delete solid props (including [game props](Building-a-Level#game-props)),
* you run [Optimize Level](Building-a-Level#big-imported-levels-optimize-level).

## Low cover

Low cover (sandbags, crates) isn't tall enough to cut the NavMesh on its own, so without help enemies try to walk
through it and get stuck. **Set Up and Bake** adds a blocker to every cover volume.

If you only added cover and don't want a full bake:

1. Click **Blackwood Mod SDK > NavMesh > Block Cover Volumes**.

## Checks

| Message | What to do |
|---|---|
| `NAV_LAYERS` | The NavMesh Surface bakes render meshes or misses layers enemies collide with. **NavMesh > Set Up and Bake**. |
| `NAV_COVER` | Cover volumes don't keep the NavMesh off them. **NavMesh > Set Up and Bake**. |
| `GAME_PREFAB_NAVMESH` | Set the NavMesh Surface's **Collect Objects** to *All* and bake again. |
| `NAV_AGENT` | The agent size differs from the game's enemies. Run **Set Up Project**, then bake again. |
