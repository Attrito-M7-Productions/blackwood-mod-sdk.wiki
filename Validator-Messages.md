# Validator Messages

The validator checks your mod when you click **Validate**, **Build**, **Build and install into game** or
**Publish to Workshop** in the [Mod Manager](Mod-Manager).

* **Errors** stop the build.
* **Warnings** build, but something won't work as you expect in the game.
* **Info** is advice.

Most messages name the object. Click them in the Mod Manager to select it. The **?** next to a message opens the
Creator Guide at that message.

![Validator messages in the Mod Manager](images/mod-manager-messages.png)

To find a code on this page, press Ctrl+F and type it.

### Project

| Code | | What to do |
|---|---|---|
| `UNITY_VERSION` | Error | Open the project with the Unity version the SDK was made for. |
| `COLOR_SPACE` | Error | The project is in Gamma; the game is Linear. Run **Set Up Project**, then bake the lighting again. |
| `LIGHTMAP_ENCODING` | Error | Lightmaps aren't stored at High quality like the game's. Run **Set Up Project**. |
| `PROJECT_LAYERS` | Warning | Your layers differ from the game's. Run **Set Up Project**. |
| `PROJECT_TAGS` | Info | Some of the game's tags are missing. Run **Set Up Project**. |
| `RENDER_PIPELINE` | Error | The project isn't on HDRP: materials would be pink in the game. Run **Set Up Project**. |
| `NAV_AGENT` | Warning | The NavMesh agent size differs from the game's enemies, so the NavMesh leads them through gaps they don't fit. Run **Set Up Project**, then bake the NavMesh again. |
| `HDRP_SETTINGS` | Warning | HDRP is on, but not with the game's settings. Run **Set Up Project**. |
| `LOOK_DEFAULT_PROFILE` | Error | HDRP isn't set up like the game. Run **Set Up Project**. |
| `STEAM_AUDIO_DUPLICATE` | Error | Delete the project's own Steam Audio; the SDK brings the game's. |
| `STUB_MISSING` | Error | The SDK's copy of the game's components isn't loaded: a script in the project shadows it (see `RUNTIME_SCRIPTS`), or reinstall the SDK. |
| `RUNTIME_SCRIPTS` | Error | Delete C# scripts from the project; mods can't have code. |

### The mod

| Code | | What to do |
|---|---|---|
| `MOD_NULL`, `MOD_ROOT` | Error | The definition has to be an asset inside the mod's folder. |
| `MOD_ID` | Error | 3-32 characters: lowercase letters, digits, `-`, `_`. |
| `MOD_DUPLICATE` | Error | Two definitions use the same id: change one. |
| `MOD_VERSION` | Error | Use `1.2.3` (or `1.2.3-beta.1`). |
| `MOD_GAMEVER` | Error | Min/Max Game Version has to be a version number, or empty. |
| `MOD_DEP` | Error | A dependency has an invalid mod id. |
| `MOD_NAME`, `MOD_AUTHOR` | Warning | Fill in the display name and author. |
| `NO_PREVIEW` | Info | No preview image: the card shows a placeholder. Pick one on the definition. |
| `PREVIEW_FORMAT` | Warning | The preview image has to be a PNG or JPG file. |
| `PREVIEW_TOO_BIG` | Warning | The preview image is over 1 MB, Steam's limit. Save it smaller (a JPG). |
| `PREVIEW_IN_MOD` | Warning | Move the preview image outside the mod folder, or it's packed into the mod too. |
| `MOD_EMPTY` | Warning | The mod folder has no content. |
| `MOD_CODE` | Error | Remove the script file from the mod. |
| `ENTRY_SCENE` | Error | The entry scene has to be inside the mod's folder. |
| `NO_ENTRY_SCENE` | Info | No entry scene: a content-only mod. |
| `SHADER_NOT_HDRP` | Warning | A material uses a shader the game can't draw (it shows pink). Use `HDRP/Lit` or another HDRP shader. |
| `MISSING_SCRIPT` | Error | Something has a missing script (a component from a package the game doesn't have). Remove it. |
| `SCENES_SKIPPED` | Warning | Save your scenes and validate again. |
| `OUTSIDE_ASSETS` | Warning | The mod uses assets outside its folder; they get packed in. Move them into the mod folder. |

### Game parts

| Code | | What to do |
|---|---|---|
| `GAME_ONLY` | Error | Remove the component: it touches progress, Steam or the game's menus. |
| `CORE_IN_MOD` | Error | Remove it: the game provides it when it runs your mod. |
| `LEAVES_RUN` | Error | Mods can't load scenes; end the run through the mission coordinator. |
| `CORE_TARGET` | Error | The event calls the game's core, which isn't in your scene: call the mission coordinator instead. |
| `EVENT_NO_TARGET` | Warning | An event call has no target and does nothing. |
| `ENCOUNTER_SETUP` | Error | An encounter is missing its post selector; build encounters with the Wave Kit or the Encounter Kit. |
| `GAME_PREFAB_UNKNOWN` | Error | A game prop placeholder asks for a prop this game version doesn't have. Replace it from **Game Prefabs**. |
| `GAME_PREFAB_BROKEN` | Info | That game prop has missing scripts in the game itself; it behaves as in the game's levels. |
| `GAME_PREFAB_NAVMESH` | Warning | Set the NavMesh Surface's **Collect Objects** to *All* and bake again, or enemies walk through solid props. |
| `NAV_LAYERS` | Warning | The NavMesh Surface bakes render meshes or misses layers enemies collide with, so the NavMesh runs through solid things. **NavMesh > Set Up and Bake**. |
| `NAV_COVER` | Warning | Cover volumes don't keep the NavMesh off them, so enemies path through low cover and get stuck. **NavMesh > Set Up and Bake**. |
| `TAKEDOWN_WALL` | Warning | A wall takedown has no Level wall behind it. |

### Enemies and waves

| Code | | What to do |
|---|---|---|
| `POOL_TYPE`, `POOL_WEAPON`, `POOL_MELEE` | Error | The spawner or enemy preset uses an enemy type, weapon or melee item the game doesn't have. The message lists the valid ones. |
| `SPAWN_NO_ENEMY` | Warning | The spawner has no enemy preset. |
| `POOL_WEAPON_CAP`, `POOL_MELEE_CAP` | Error | A wave puts more of one weapon (or melee item) in enemies' hands than the game can; the rest spawn without it. Mix weapons or split the wave. |
| `POOL_PREWARM` | Warning | A wave needs more than the game keeps ready, which can hitch mid-fight. Fine for a few. |
| `POOL_CARRYOVER` | Info | Bodies from the previous wave stay for a while, so counts can run higher. |
| `PICKUP_WEAPON` | Error | A weapon pickup names a gun the game doesn't have, so nothing appears. **Create > Set Weapon of Selected Pickups...**. |
| `PICKUP_WEAPON_CAP` | Error | Pickups of one gun plus the most enemies holding it in one wave are more than the game's pool has. Use another gun for some. |
| `PICKUP_ATTACHMENTS` | Error | Weapon pickups can't carry attachments. Clear the pickup's weapon mod config; to hand out a fitted gun, set it in the starting loadout (**Mod Rules > Attachments**). |

### Cutscenes

| Code | | What to do |
|---|---|---|
| `CUTSCENE_NO_TIMELINE` | Error | The cutscene has no Timeline, or its Director Script isn't set. Press **Build** in the Cutscene Kit. |
| `CUTSCENE_CAMERA` | Error | No Cinemachine track named `cameraTrack`: the game only puts that track on screen. |
| `CUTSCENE_ENEMIES_STUCK` | Error | The cutscene spawns enemies but never hands them to an encounter: they'd stand frozen after it. Press **Build**. |
| `CUTSCENE_ENEMY_TRACK` | Warning | An enemy has no `_GetXEnemy` track and stands where it spawned. |
| `CUTSCENE_CAMERA_PRIORITY` | Warning | A cutscene camera's priority isn't -1, so it can take over the game camera outside the cutscene. |
| `CUTSCENE_INTRO` | Warning | A before-wave cutscene isn't played by its wave. Press **Build** in the Cutscene Kit. If the mission has fewer waves now, set **Before Wave** to one it has (the message says how many), then Build. |
| `CUTSCENE_DELETED` | Error | A cutscene was deleted from the Hierarchy and its wave has nothing to start it. Open the Cutscene Kit: it puts the wave's start back. Use the kit's **Delete** next time. |
| `CUTSCENE_OUTRO` | Warning | A cutscene set to play when the last wave is cleared isn't played by it (the waves were regenerated, or the last wave is endless). Press **Build** (or **Set Up And Wire**). |
| `CUTSCENE_AREA` | Warning | A cutscene set to play when the player walks in has no Trigger Area. Press **Build** (or **Set Up And Wire**). |
| `CUTSCENE_PREVIEW_MODEL` | Warning | A model on a cutscene's player or enemy track isn't tagged EditorOnly: it goes into the mod and stands in the level. Tag it EditorOnly, or use **Preview With Stand-ins**. |
| `CUTSCENE_ANIM_NOT_HUMANOID` | Warning | An animation on the player's or an enemy's track isn't humanoid, so nobody moves during it. Unity imports models as Generic: select the model, set **Rig > Animation Type** to **Humanoid**, press **Apply**, and put the clip on the track again. |
| `CUTSCENE_PREVIEW_CAMERA` | Warning | A camera on a cutscene's camera track isn't tagged EditorOnly: it goes into the mod and renders in the level. Tag it EditorOnly, or use **Preview Through The Cameras**. |
| `CUTSCENE_RACE` | Warning | A race intro or finish cutscene isn't the one the race track plays, or there's no track. Press **Build**. |

### Rules

| Code | | What to do |
|---|---|---|
| `RULES_WEAPON_UNKNOWN` | Error | A loadout slot is set to a weapon the game doesn't have, or none is picked. Pick one in **Mod Rules**. |
| `RULES_WEAPON_SLOT` | Error | A primary weapon in the secondary slot or the other way round. The game would put it in its own slot. |
| `RULES_ATTACHMENT_UNKNOWN` | Error | A loadout attachment isn't one the game has. Pick it again in **Mod Rules**. |
| `RULES_ATTACHMENT_FIT` | Error | A loadout attachment doesn't fit that gun, or the gun has no such slot. |
| `RULES_MELEE_UNKNOWN` | Error | The loadout's melee item isn't one the game has. |
| `RULES_DAMAGE` | Error | A damage setting is outside 0.25x-4x. |
| `RULES_HEALTH` | Error | Starting health has to be 1-100 (or the game's). |
| `RULES_ARMOR` | Error | Starting armor has to be 0-200 (or the game's). |
| `RULES_LOW_HEALTH` | Warning | Very low starting health with regeneration off: one or two hits end the run. |
| `RULES_DIFFICULTY` | Error | The locked difficulty doesn't exist. Pick one in **Mod Rules**. |
| `RULES_START_EMPTY` | Warning | The weapon set to be in hand at the start is *None*: the player starts holstered. |
| `RULES_NO_RESERVE` | Warning | A weapon starts with 0 reserve rounds: only its loaded magazine, then pickups. |
| `RULES_UNARMED` | Info | No weapons and no melee item: fine for a pickup-only map. |

### Time trials

| Code | | What to do |
|---|---|---|
| `RACE_NO_START` | Error | There's a track but no Car Start. Place one in the **Race Kit**. |
| `RACE_CAR_UNKNOWN` | Error | The Car Start names a car the game doesn't have. Pick one in the **Race Kit**. |
| `RACE_NO_CHECKPOINTS` | Error | The track has no checkpoints. It needs at least the finish line. |
| `RACE_CHECKPOINT_MISSING` | Error | The checkpoint list has an empty slot (a deleted gate). Remove it in the **Race Kit**. |
| `RACE_CHECKPOINT_TWICE` | Error | The same gate is in the list twice. Place another gate instead. |
| `RACE_START_IN_GATE` | Error | The Car Start is inside the first gate, so it would count before the car moves. |
| `RACE_LAPS` | Error / Warning | Laps below 1, or a very long race. |
| `RACE_START_AIR` | Warning | Nothing to drive on under the Car Start: the car would fall. |
| `RACE_GATE_AIR` | Warning | Nothing under a gate. A reset puts the car there. **Put gates on the ground**. |
| `RACE_GATE_FACING` | Warning | The car reaches a gate from the side or the wrong way; only driving forward through it counts. **Aim gates along the route**. |
| `RACE_GATE_SIZE` | Warning | A very small gate is easy to miss. Make it as wide as the road. |
| `RACE_FINISH_FAR`, `RACE_FINISH_BEHIND` | Warning | On a circuit the finish line should be just in front of the Car Start. |
| `RACE_CHECKPOINT_UNUSED` | Warning | Gates that aren't in the track's list do nothing. |
| `RACE_MULTI_START`, `RACE_MULTI_TRACK` | Warning | More than one: the game uses the first. |
| `RACE_FREE_DRIVE` | Info | A Car Start without a track or drift event: the player just drives around. |
| `CORE_IN_MOD` (car parts) | Error | Mods can't carry the game's car parts (CarEntities and the like). The Car Start brings the car. |

### Drift events

| Code | | What to do |
|---|---|---|
| `DRIFT_NO_START` | Error | There's a drift event but no Car Start. Place one in the **Race Kit**. |
| `DRIFT_DURATION` | Error / Warning | The event is shorter than 10 seconds, or very long. Set its **Length**. |
| `DRIFT_MEDALS` | Error / Warning | The medal targets must go up from bronze to gold; a bronze of 0 gives every run a medal. |
| `DRIFT_CRASHES` | Error | Crashes allowed can't be negative. 0 means no limit. |
| `DRIFT_AND_TRACK` | Warning | The scene has a time trial track too. The track wins: delete one of them. |
| `DRIFT_MULTI` | Warning | More than one drift event: the game uses the first. |

### Cover

| Code | | What to do |
|---|---|---|
| `LEVEL_LAYER` | Warning | Put solid level geometry on the **Level** layer. |
| `COVER_TAG` | Warning | Cover colliders need the cover tag; use the Cover Kit. |
| `COVER_NOT_SOLID` | Warning | A cover volume doesn't overlap a solid prop on Level: the player would hide behind nothing. |
| `NO_PLAYER_COVER` | Info | The level has encounters but no player cover. Use **Fit Cover To Selected Props**. |
| `POST_FACING` | Warning | A cover post's blue axis has to point at its cover. |
| `POST_NO_ZONE` | Warning | Posts outside every hardpoint zone are never used. Grow the zone (the Wave Kit refits it). |
| `ZONE_NO_COVER` | Warning | A hardpoint zone has no cover posts in it. |
| `POSTS_MISSING` | Error | The post library still lists cover posts you deleted, so enemies stand where they spawn. **Blackwood Mod SDK > Create > Refresh Post Library**. |

### Lighting and look

| Code | | What to do |
|---|---|---|
| `LIGHTING_NOT_BAKED`, `PROBES_NOT_BAKED`, `REFLECTIONS_NOT_BAKED` | Warning | **Blackwood Mod SDK > Lighting > Bake Lighting**. |
| `PROBES_NO_SKY` | Warning | The probe lighting is baked without sky light, so the shade comes out nearly black in the game. **Lighting > Bake Lighting** sets the static lighting sky from the stage look and bakes again. |
| `DAYLIGHT_EXPOSURE` | Warning | A full-daylight sun with the game's automatic exposure, which stops at EV 14: sunlit surfaces burn out to white and skin turns orange. **Lighting > Exposure...**, about EV 14.5. |
| `MULTIPLE_SUNS` | Warning | More than one sun is on. Imported environments often bring their own sun, which doubles the daylight and washes the level out in the game. Turn it off and keep the Sun from **GameObject > Blackwood Mod SDK > Lighting > Sun and Moon**. |
| `MATERIAL_TOO_WHITE` | Warning | Untextured materials near pure white blow out in the game: its exposure is set for real surfaces. Use a grey Base Color (0.3-0.6) or a texture. |
| `VOLUME_LAYER` | Error | A volume isn't on the **PostProcess** layer. The game's camera only reads that layer, so the look wouldn't show in the game (the Scene view shows every layer). Set the layer, or pick the look again with **Lighting > Stage Look...**. |
| `LOOK_NOT_GAME` | Error | Volumes have to use one of the game's stage looks (**Lighting > Stage Look...**) or be the exposure adjustment (**Lighting > Exposure...**). |
| `EXPOSURE_RANGE` | Error | The exposure adjustment is outside -2..16 EV, or the baked light is more than x32. Set it in **Lighting > Exposure...**. |
| `NO_STAGE_LOOK` | Warning | Pick a stage look. |
| `SHADOWS_ONE_SIDED` | Info | Static renderers cast shadows from one side only; single-sided walls and roofs leak light. **Lighting > Two-Sided Shadows**, then bake again. |
| `NO_OCCLUSION` | Info | Big level: bake occlusion culling (Window > Rendering > Occlusion Culling). |

### Performance

| Code | | What to do |
|---|---|---|
| `PERF_RENDERERS` | Warning | More than about 4000 renderers: the game will run slowly however small each one is. **Blackwood Mod SDK > Optimize Level...** removes the hidden ones and merges the rest. |
| `PERF_COLLIDERS` | Warning | More than about 3000 mesh colliders: physics, bullets and the enemies' sight checks slow down. **Optimize Level...** merges them; small props often need no collider at all. |

### Sound

| Code | | What to do |
|---|---|---|
| `SOUND_NOT_ROUTED`, `SOUND_FOREIGN_MIXER` | Error | Route every AudioSource to a group of the game's mixer (**Sound > Route Selected Sounds To...**). |
| `SOUND_TOP_GROUP` | Warning | Route to the group that matches the sound (ambience: *AMB Environmental Loop*), not above the volume sliders. |
| `NO_STEAM_AUDIO`, `STEAM_AUDIO_NOT_EXPORTED`, `REVERB_NOT_BAKED` | Warning | **Sound > Add Steam Audio to Scene**, then **Bake Steam Audio**. |
| `MUSIC_NO_STAGES` | Error | The level music has no stage asset, or the asset has no stages: the game turns the level's music off. **Sound > Add Level Music** makes one. |
| `MUSIC_NO_PLAYER` | Error | Something plays a music stage but the scene has no level music. **Sound > Add Level Music**. |
| `MUSIC_UNKNOWN_STAGE` | Error | An event (or an *Auto Advance To*) names a stage the music asset doesn't have. Names are case-sensitive. |
| `MUSIC_SPATIAL_SAME_OBJECT`, `MUSIC_SPATIAL_MISSING` | Error | A stage with *Use Spatial Source* needs a 3D AudioSource on a separate object (a radio prop) in *Spatial Source*. |
| `MUSIC_TWO_PLAYERS` | Warning | Only the first level music is used. Keep one and put every track on its stages. |
| `MUSIC_GROUP` | Warning | Route the level music's AudioSource to *Music*, so the Music slider controls it. |
| `MUSIC_STAGE_CLIP`, `MUSIC_STAGE_NAME` | Warning | A stage without a clip plays nothing; one without a name (or a duplicate name) is skipped. |
| `MUSIC_CLIP_IMPORT` | Warning | **Sound > Use Game Music Import Settings**: music streams from disk instead of sitting in memory. |


