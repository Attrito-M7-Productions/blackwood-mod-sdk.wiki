# Look and Lighting

Mods always look like the game: their lighting and colour come from the game's **stage looks**.
You pick a look and bake the light. That's usually all.

## Step by step

### 1. Add the lighting setup

1. Open your level scene.
2. Click **Blackwood Mod SDK > Lighting > Add Lighting Setup to Scene**.

What it does (it's safe to run again):

* Marks the level static for baking.
* Adds the game's **Sun and Moon** if there is no directional light.
* Adds a **stage look** if there is none.
* Adds a probe volume and a reflection probe sized to the level.
* Picks the fast **draft** bake settings if none are set.

Everything goes under a `Lighting` object in the Hierarchy.

### 2. Pick a stage look

1. Click **Blackwood Mod SDK > Lighting > Stage Look...**.
2. Pick one of the game's looks from the list (they start with `bw_`, for example `bw_Chapter1_Subway`,
   `bw_WarehouseSidemission`, `bw_DVDStoreNight`).

The look is the colour grading, fog, sky and exposure of one of the game's levels.

### 3. Bake

1. Click **Blackwood Mod SDK > Lighting > Bake Lighting**.

Bakes use the fast **draft** settings while you work.
Before you publish:

1. Click **Blackwood Mod SDK > Lighting > Use Final Settings (release quality)**.
2. Click **Bake Lighting** again.

To go back to quick bakes: **Lighting > Use Draft Settings (fast bake)**.

Bakes take their sky light from the scene's static lighting sky. **Lighting Setup**, **Stage Look...** and
**Bake Lighting** point it at the stage look's sky for you. Without it, the shade comes out nearly black in the game.

## Day or night

The lighting setup adds the day sun. For night:

1. Click **GameObject > Blackwood Mod SDK > Lighting > Sun and Moon - Night**.
2. Bake again.

**Sun and Moon - Day** puts the day rig back. Keep only one sun on (`MULTIPLE_SUNS`).
Imported environments often bring their own sun: turn it off.

## Exposure

**Blackwood Mod SDK > Lighting > Exposure...** sets a fixed exposure and how strong the baked light is, on top of the
stage look. Nothing else of the look changes. **Higher exposure = darker.**

![The Exposure window](images/exposure.png)

1. Set **Fixed exposure (EV)**.
2. Set **Baked light** (it multiplies the lightmaps and probes).
3. Click **Apply**.

**Remove (back to the game's exposure)** takes it away.

Two cases need it:

* **Outdoors in full sun.** The game's automatic exposure stops at EV 14, a stop short of daylight, so sunlit streets
  burn out to white, colours wash out and skin turns orange. About **EV 14.5** looks right.
  The Day sun (Lighting Setup, or **Sun and Moon - Day**) adds it by itself.
* **Levels lit for another pipeline or brightness**, like an imported night city: the automatic exposure would brighten
  a dark night into day, and lamps baked for another pipeline come out dim. Night streets: about **5-6**.
  Raise **Baked light** for baked lamps that come out too dim.

## Light leaks

Walls and roofs made of single-sided planes let the sun through from behind.

1. Click **Blackwood Mod SDK > Lighting > Two-Sided Shadows**.
2. Bake again.

It makes every static renderer cast shadows from both sides.

## Occlusion culling (big levels)

For a big level, bake occlusion culling: **Window > Rendering > Occlusion Culling**, then **Bake**.
The game uses it for your mod scene.

## Checks

| Message | What to do |
|---|---|
| `LIGHTING_NOT_BAKED`, `PROBES_NOT_BAKED`, `REFLECTIONS_NOT_BAKED` | **Lighting > Bake Lighting**. |
| `PROBES_NO_SKY` | The probes were baked without sky light. **Lighting > Bake Lighting** again. |
| `NO_STAGE_LOOK` | Pick a stage look. |
| `DAYLIGHT_EXPOSURE` | Full sun with the game's automatic exposure. **Lighting > Exposure...**, about EV 14.5. |
| `MULTIPLE_SUNS` | More than one sun is on. Keep the SDK's. |
| `MATERIAL_TOO_WHITE` | Use a grey Base Color (0.3-0.6) or a texture. |
| `VOLUME_LAYER` | A volume isn't on the PostProcess layer. Pick the look again with **Stage Look...**. |
| `LOOK_NOT_GAME` | Volumes have to use one of the game's stage looks, or be the exposure adjustment. |
| `EXPOSURE_RANGE` | Exposure outside -2..16 EV, or baked light over x32. |
| `SHADOWS_ONE_SIDED` | **Lighting > Two-Sided Shadows**, then bake again. |
| `NO_OCCLUSION` | Big level: bake occlusion culling. |
| `COLOR_SPACE`, `LIGHTMAP_ENCODING` | Run **Set Up Project**, then bake again. |
