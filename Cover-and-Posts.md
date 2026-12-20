# Cover and Posts

Two kinds of cover, set up the way the game's own levels do it:

* **Cover volumes**, for the player: an invisible box over a solid prop. The player takes cover on it, and vaults or
  climbs it depending on its height.
* **Cover posts**, for the enemies: points on the NavMesh where enemies stand to fight from cover.

## The quick way: fit cover to props

Do this after the [NavMesh](NavMesh) is baked, so the posts land on it.

1. Select the props you want people to fight around (crates, low walls, cars). They need colliders on the **Level** layer.
2. Click **GameObject > Blackwood Mod SDK > Cover > Fit Cover To Selected Props (Player + Enemies)**.

What you should see:

* A cover volume over each prop, under `Cover Volumes` in the Hierarchy. Its type comes from the prop's height:
  * up to 1.2 m: the player vaults over it,
  * up to 1.9 m: the player climbs it,
  * taller: cover only.
* Cover posts around each prop, for the enemies, on the NavMesh, 1.04 m or more apart.

Run it again after you move props. Volumes already in place, and posts close to one that's already there, are skipped.

**Player only:** **GameObject > Blackwood Mod SDK > Cover > Fit Player Volumes Only** adds the volumes without posts.

## Single cover volumes

To place one by hand, use **GameObject > Blackwood Mod SDK > Cover** and pick:

| Item | Player can |
|---|---|
| **Low Cover - Vault** | take cover, vault over |
| **Low Cover - Slide Vault** | take cover, slide over |
| **High Cover - Climb** | take cover, climb up |
| **Tall Cover - No Parkour** | take cover only |

Then move and scale the box so it sits over a solid prop on the Level layer.

A cover volume doesn't stop bullets or enemy sight on its own. It has to sit over something solid on the Level layer,
or the player hides behind nothing (`COVER_NOT_SOLID`).

## Cover posts and open posts

Enemies move between **posts**:

* **Cover Post**: a spot behind cover. Its **blue axis** must point at the cover (toward where the player will be).
  Low cover: the enemy pops up. High cover: the enemy leans out to the side.
* **Open Post**: a spot in the open, with no cover.

To add one by hand:

1. Click **GameObject > Blackwood Mod SDK > Cover Post** (or **Open Post**).
2. Put it on the NavMesh, within 1 m of the cover.
3. Turn it so its blue axis points at the cover.

Posts are listed in the **Post Library** (under `Encounter_GlobalSetup` in a wave mission).
If you delete posts by hand, click **Blackwood Mod SDK > Create > Refresh Post Library**. Otherwise the library still
lists them and enemies stand where they spawn (`POSTS_MISSING`).

## Hardpoint zones

A **Hardpoint Zone** is the area enemies fight in. Only posts inside a zone are used.

* The [Wave Kit](Wave-Kit) makes one zone and fits it over all posts each time you generate waves.
* To add one by hand: **GameObject > Blackwood Mod SDK > Hardpoint Zone**.

## Encounters without the Wave Kit

**GameObject > Blackwood Mod SDK > Encounter Kit** (or **Blackwood Mod SDK > Create > Encounter Kit**) makes the parts of
one combat encounter wired together the way the game's levels wire them: a post library with two cover posts and two
open posts, a hardpoint coordinator with one zone, and an encounter coordinator with enemy spawners.
**GameObject > Blackwood Mod SDK > Enemy Spawner** adds one more spawner.

For a wave mission, use the [Wave Kit](Wave-Kit) instead: it builds all of this for you.

## Checks

| Message | What it means |
|---|---|
| `LEVEL_LAYER` | Solid level geometry isn't on the Level layer. |
| `COVER_TAG` | A cover collider is missing the cover tag. Use the Cover menu. |
| `COVER_NOT_SOLID` | A cover volume isn't over a solid prop on Level. |
| `NO_PLAYER_COVER` | The level has encounters but no player cover. |
| `POST_FACING` | A cover post's blue axis doesn't point at its cover. |
| `POST_NO_ZONE` | Posts outside every hardpoint zone are never used. |
| `ZONE_NO_COVER` | A hardpoint zone has no cover posts in it. |
| `POSTS_MISSING` | Deleted posts are still in the library. **Create > Refresh Post Library**. |
