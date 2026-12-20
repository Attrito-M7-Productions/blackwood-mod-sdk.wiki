# Changelog

What changed in each released version, from the [GitHub releases](https://github.com/Attrito-M7-Productions/blackwood-mod-sdk/releases). Each release has the `.tgz` to download.

After updating, run **Blackwood Mod SDK > Set Up Project (Layers, Tags, HDRP)** again (see [Install](Install#updating-the-sdk)).

## 0.22.5

Drift events: a new kind of car mod.
* Race Kit: **Create Drift Event** turns a level with a Car Start into a timed score attack in the game's car, with the
  scoring of the game's Parking Lot challenge (drifts, burnouts, speed, 180 spins, J-turns, chains and multipliers,
  crashes). Set the length, the bronze, silver and gold scores and the crashes allowed.
* The game shows a drift HUD (time, best, score, multiplier, medal targets, the live chain by the car), a results
  screen, the player's best score and a Steam leaderboard per event, listed under **Drift Events** in the Workshop
  menu. The mod's category becomes Drift Events by itself (or pick it in the mod definition).
* New validator checks: `DRIFT_NO_START`, `DRIFT_DURATION`, `DRIFT_MEDALS`, `DRIFT_CRASHES`, `DRIFT_AND_TRACK`,
  `DRIFT_MULTI`.
* Creator Guide: "A drift event, step by step".
* Race Kit, time trials: **Ghost to race** picks whose ghost the player races: their own best (as before), the
  player one place above them on the track's Steam leaderboard, or the leaderboard's number 1. Offline it's their
  own best.
* Time trials: the key that put the car back on the last checkpoint is gone. The car is still put back when it falls
  off the track or lies flipped.
* Needs the game update with drift events. An older game lists the mod but has no drift scoring.
* Cutscene Kit: **Make It By Hand In The Timeline**, the way the game's own missions make cutscenes. The kit sets the
  cutscene up and wires it into the mission, and Build (now **Set Up And Wire**) never changes its tracks. **Add Camera
  From Scene View** and **Add Action** (enemy shoots or dies, player cover, guns, sound fades) work at the playhead.
* Cutscene Kit: **Plays** picks what starts a cutscene: before a wave, when the last wave is cleared (the outro; the
  mission ends after it), when the player enters a trigger area, or nothing (call it yourself).
* Cutscene Kit: **Preview With Stand-ins** puts white copies of the game's player and enemy on the cutscene's player
  and enemy tracks, so the cutscene can be scrubbed or played in the Timeline window with people in it. Saved with the
  scene but EditorOnly, so never in the mod. New game export: Blackwood > Mod SDK > Export Cutscene Stand-ins.
* Cutscene Kit: **Preview Through The Cameras** puts an EditorOnly preview camera on the cutscene's camera track, so
  the Game view shows the cutscene's own shots while it's scrubbed or played in the Timeline window.
* Fix: a cutscene saved while previewed (stand-ins, preview camera) kept its black fade on, and the game showed a
  black screen from the moment the map loaded. The kit puts its fade, title and camera hand-over back to rest, and
  every mod build does too (and saves the scene) before packing.
* Fix: Open Timeline didn't switch an already open Timeline window to the chosen cutscene. It now opens that
  cutscene in the window every time.
* Fix: the white stand-ins are body only. The player had the rifle sling on, and the enemy had all four detail
  levels of its model stacked on top of each other. After an SDK update the stand-ins reload their mesh if Unity kept
  the old one (the player didn't show at all).
* Validator: CUTSCENE_OUTRO, CUTSCENE_AREA, CUTSCENE_PREVIEW_MODEL, CUTSCENE_PREVIEW_CAMERA, CUTSCENE_ANIM_NOT_HUMANOID
  (a clip on the player or an enemy that isn't humanoid, like a Mixamo download left on Generic: nothing moves; Build
  on a hand-made cutscene says so too).
* Example mod (Wave Arena): removed the placeholder synth hum (the Ambient Loop object and `arena_hum.wav`). The
  example now has no sound of its own.
* Example mod (Wave Arena): passes its own validator again. NavMesh rebaked from colliders with the cover volumes kept
  off it (`NAV_LAYERS`, `NAV_COVER`), a daylight exposure of EV 14.5 (`DAYLIGHT_EXPOSURE`), two-sided shadows and the
  lighting rebaked with the stage look's sky (`PROBES_NO_SKY`). New preview card.

## 0.22.4
Fixes found by a first-time user recording a cutscene, and an edge-case sweep of the Cutscene Kit.
* Cutscene Kit, the player: when the last step was a walk, the player kept walking past its mark until the cutscene
  ended, so gameplay started from the wrong spot. The player now stops on the mark and stands until the end.
* Cutscene Kit, the player: a step cut off by the end of the cutscene put the game camera where the step would have
  ended, not where the player was. The hand-over now starts from where the player really is.
* Cutscene Kit, enemies: an enemy with a walk and no action froze mid-stride on its mark. It now stands there.
* Cutscene Kit, shots: Build wrote the game-camera end into the last shot. Adding a shot afterwards left the earlier
  shot gliding to a spot behind the player. The plan now keeps each shot's own end.
* Cutscene Kit, shots: a fade-in with a short first shot and a fade cut flashed the picture for a moment. Overlapping
  fades now stay dark.
* Cutscene Kit: subtitles placed after the end of the cutscene now count towards the missing length.
* Cutscene Kit, waves: after the Wave Kit made fewer waves, a cutscene for a wave that's gone kept a call to the
  deleted wave, and the validator said "Press Build", which didn't help. Build now drops the call, and the validator
  says how many waves there are and to pick one of them.
* Cutscene Kit window: the last shot's end shows "End: the game camera (automatic)" instead of a greyed-out button.
  "Make The Player Act (Steps)" is now **Add Player Step**, with a line explaining steps.
* Lighting and Look: Create Lighting Setup, Set Stage Look and Bake Lighting could stop with a NullReferenceException
  from HDRP when the editor hadn't drawn a frame yet (just after opening the project, or in a batch build). The
  baking sky is now set without that.
* Creator Guide rewritten for first-time users: a list of Unity's window names, setup and the first hour as one action
  per line (with how to find the game's hidden Mods folder), the cutscene section step by step in the order that works
  (add all the shots, then set their ends), and a Testing section for "I don't see my changes" and "my mod shows
  twice". The README is now a short start page.
* Mod Manager: Build and install now writes a Console line naming the folder it installed into, checks every file
  arrived, shows a message when it's done, and says so when the game is holding the files. A failed or interrupted
  build is reported instead of failing silently.

## 0.22.3
* Cutscene Kit: pressing **Build** while the Timeline window showed the cutscene filled the Console with
  `MissingReferenceException: ... CinemachineTrack has been destroyed` and GUI errors every frame (Build remakes the
  tracks and the window kept drawing the old ones). Build now refreshes the Timeline window.

## 0.22.2
* Cutscene Kit, easier first cutscene (from a first-time user: "built it, nothing happens"):
  * The cutscene is only as long as its shots. When the player's steps, the enemies or the title need more time, the
    kit now says so under **Length** and **Make The Last Shot Longer** adds what's missing. Build notes about things
    being cut off show as warnings.
  * **Delete** deletes a cutscene properly: the wave it played before starts on its own again, the Timeline window lets
    go of it (deleting the object while the Timeline window showed it threw errors every frame), and its timeline and
    plan go to the Recycle Bin.
  * A cutscene deleted straight from the Hierarchy used to leave its wave with nothing to start it (the mission stalled
    at that wave). Opening the Cutscene Kit now puts the wave's own start back, and the validator reports it as
    `CUTSCENE_DELETED` (an error).
  * After **Build**, the kit says it only changed the scene, and the new **Build Mod And Install Into Game** button saves
    the scene, builds the mod and installs it, like the Mod Manager's button.
* Game: a mod's cutscene that starts while the loading screen is up (the intro always does) now waits on its first
  frame until the loading screen is gone, so its first second isn't lost. Needs the next game update; until then
  intros start under the loading screen as before.

## 0.22.1
* Cutscene Kit: enemies can use your own animations. Pick *(your own clip)* for an enemy's **Walk** or **Then** and
  drop in any humanoid clip (a Mixamo download with Rig set to Humanoid, say). A walk needs root motion: the enemy moves
  as far as the clip does, and the kit says so when a clip doesn't move. Your clips are packed into the mod.

## 0.22.0

The wave pressure ramp and the race cutscenes need a game update with the new fields; until then the game ignores them. Everything else works with the current game.

* Wave Kit: new option **Enemies push harder each repeat** for the endless last wave. Flanking turns on (enemies circle
  behind a player who hides), flankers move in sooner and closer every round, and every 2 rounds one more enemy attacks
  and one fewer camps, from the wave as authored. Fine-tune it on BW Wave Escalation (rampPressure and its steps and
  limits). Needs a game build with the new fields; older games ignore it. From Hong Kong Holdout, where enemies in the
  later waves camped out of sight.
* Cutscene Kit: cutscenes can play before any wave, not only the intro. Tick **Plays Before A Wave** and set **Before
  Wave**: the cutscene plays when the wave before it is cleared, and that wave starts when it ends. With **Enemies From
  The Wave** its enemies walk in during the cutscene and then fight as that wave. Without a player animation the
  player stays where they are and gameplay cuts back from the last shot; with one they're moved to the cutscene's
  spot. Changing the wave rewires it (the old wave switches on by itself again), and Wave Kit regenerates keep it.
  One cutscene per wave: building a second one for a wave that already has one is refused with a message, instead of
  silently taking the stage from the first.
* Cutscene Kit: the player can act. **Make The Player Act** gives the player steps, one after another: a walk or
  sprint goes to the step's mark, an idle or other standing animation plays in place turned to face it, with a short
  crossfade between steps. **Hide The Gun** per step hides the player's guns (the game's own weapon signals) and they
  always come back at the end, skipped or not. The player stays where the last step ends, and the last shot ends on
  the game camera behind them there. The Scene view shows the path and where the player ends up.
* Cutscene Kit for time trials: **New Race Intro** plays once the player is in the car, before the countdown, and
  starts as a flight along the track that ends exactly on the driving camera. **New Finish** plays when the car crosses
  the finish line, before the results, moved onto the car where it stopped, with shots around the car. The player stays
  seated and can't drive while they play. Needs a game build with BW Race Track's new Intro / Finish Cutscene fields.
  New validator message CUTSCENE_RACE.
* Fix: validating a mod with prefabs in its folder threw "The scene is invalid" in the cutscene check (0.21.0).

## 0.21.0

Covers everything since 0.18.7 (0.19.0 and 0.20.0 were not published on GitHub).

* Cutscene Kit (Blackwood Mod SDK > Cutscene Kit): cutscenes built like the game's own. Camera shots that move from a
  start to an end view, enemies from the game's pool that walk in and taunt or aim, the player in the gameplay pose or
  one of the game's animations, a title card, subtitle lines, skip, and a camera hand-over to gameplay. Intros play
  when the mission starts and hand their enemies to wave 1; the Wave Kit keeps them wired when it regenerates waves.
  Ships 18 of the game's humanoid animations. New validator messages CUTSCENE_*. Hong Kong Holdout has the first one.
* Cutscene Kit transitions: each shot blends, fades through black or cuts from the one before (Auto picks a blend for
  close cameras, a fade for far ones). Cameras move at an even speed through cuts and ease only at the start and end,
  the cutscene fades in from black, and the last shot ends on the game camera so gameplay takes over without a jump.
* Mod builds leave out the SDK's editor-only assets (cutscene plans).
* NavMesh: new menu Blackwood Mod SDK > NavMesh > Set Up and Bake. It sets up the NavMesh Surface like the game's levels
  (colliders, the layers enemies collide with), keeps the NavMesh off cover volumes, bakes and saves it, moves or
  removes cover posts left off the NavMesh, and checks every spawn can reach the Player Start. From Hong Kong Holdout,
  where enemies walked into piles of trash bags too low to cut the NavMesh and got stuck.
* New cover volumes keep the NavMesh off them (NavMesh > Block Cover Volumes adds this to existing ones).
* Set Up Project sets the NavMesh agent to the game's enemies (radius 0.31, height 1.62, slope 30, step 0.47).
  New validator messages NAV_AGENT, NAV_LAYERS and NAV_COVER.
* Lighting > Two-Sided Shadows: static renderers cast shadows from both sides, so single-sided walls and roofs stop
  leaking sunlight. Validator info SHADOWS_ONE_SIDED.
* Fake interiors: GameObject > Blackwood Mod SDK > Fake Interior Box, and Create > Fake Interiors On Selected. Boxes
  show rooms with depth behind every side (interior mapping), one draw call each. Two materials (shops, homes) with
  room cubemaps rendered from the game's own interiors. Made for Hong Kong Holdout's shop fronts.
* Optimize Level, Remove Hidden: sight lines now test against what is drawn (opaque render meshes), not colliders. A
  shopfront's collider often spans an opening the mesh leaves open, and the old test deleted the walls behind it. Back
  faces and cut-out materials (fabric, cables, posters with holes) no longer count as hiding anything.
* Optimize Level: new option to also remove small details (pipes, AC units, cables, grilles) under a size you choose and
  farther than a distance you choose from where players can walk. Both have sliders in the window.
* Optimize Level: big jobs skip undo and save a backup of the scene file instead (Hong Kong Holdout's merge went from
  40 minutes to a few). Merged collision is welded by position (11M collision vertices down to 1.2M).
* Wave Kit: waves now return dropped enemy guns to the pool when each wave (and each endless repeat) starts. Before,
  the guns stayed on the ground, and after a few waves a gun type hit its pool cap (10 for most guns) and new enemies
  spawned unarmed ("No available weapons found for MP5"). Press Regenerate waves in the Wave Kit to apply it to an existing level.
* Validator error POSTS_MISSING: the Post Library still lists cover posts that were deleted. The game's encounter
  coordinator throws on the empty entries, so enemies never get a post and stand where they spawned. New menu
  Blackwood Mod SDK > Create > Refresh Post Library fixes it (Fit Cover already refreshed it; deleting posts by hand didn't).

## 0.20.0
* **Optimize Level...** (Blackwood Mod SDK > Optimize Level...): for imported environments made of thousands of small
  pieces. **Remove Hidden** deletes the pieces no player can see from where they can walk (sight lines from the baked
  NavMesh that connects to the Player Start). **Merge** combines the rest into one renderer per material per grid cell
  (best LOD only, compact vertex data) and one collider per cell; boxes, spheres and capsules stay. Game components,
  the kits' objects, rigidbodies and triggers are left alone. Each step is one undo. Tested on Hong Kong Holdout's
  first cut: 28089 renderers / 25967 mesh colliders to 913 / 86.
* **Daylight exposure**: the game's automatic exposure stops at EV 14, a stop short of full sun, so outdoor levels
  burned out to white. The Day sun (Sun and Moon - Day, Lighting Setup) now adds a fixed EV 14.5 exposure. New
  validator warning DAYLIGHT_EXPOSURE.
* **Bakes get sky light**: Lighting Setup, Stage Look and Bake Lighting point the scene's static lighting sky at the
  stage look's sky. Before, probe lighting baked with no sky and the shade came out nearly black in the game. New
  validator warning PROBES_NO_SKY.
* Performance budget warnings: PERF_RENDERERS (about 4000 renderers), PERF_COLLIDERS (about 3000 mesh colliders).

## 0.19.0
* **Time trials** (Blackwood Mod SDK > Race Kit): place the Car Start (the game's car), create the track and add
  checkpoint gates in driving order, the last one being the finish line. Laps (1 = sprint), countdown and reset
  settings. The Scene view draws the car, the gates with their driving direction and the route. Buttons to aim the
  gates along the route and put them on the ground, and a Demo Circuit to try it straight away.
* In the game: countdown, millisecond timing, resets to the last checkpoint (key, falling off, flipped), a marker
  over the next checkpoint, results, the player's best time and the ghost of their best run with a name tag.
* **Lighting > Exposure...**: a fixed exposure and baked light strength on top of the stage look, for levels lit for
  another pipeline (an imported night city). The validator accepts that and nothing else (EXPOSURE_RANGE); the game
  turns off any other non-look volume.
* New category **Time Trials** (set by itself when the level has a track). New validator codes RACE_*; the game's
  car parts are CORE_IN_MOD.

Install: Window > Package Manager > + > Install package from git URL: https://github.com/Attrito-M7-Productions/blackwood-mod-sdk.git#v0.21.0 (or the .tgz below).

## 0.18.7

* **Mod Rules** (Blackwood Mod SDK > Mod Rules, or Rules in the Mod Manager): a mod can set the starting loadout
  (primary, secondary, melee, weapon in hand), the ammo (game default, set reserve amounts, or infinite) and lock the
  difficulty. Everything defaults to the game's normal behaviour; the player's own loadout and difficulty come back
  when the run ends. New validator codes RULES_*.
* Mod Rules, Player: starting health and armor, health regeneration on/off, and switching off sprint, cover, parkour,
  dive, roll or weapon throw for the whole mod.
* Mod Rules, attachments: each set weapon's attachment slots (sight, muzzle, barrel, foregrip, stock, magazine,
  rails) can keep the gun's default, be emptied, or take any attachment that fits. RULES_ATTACHMENT_*.
* Wave Kit, wave actions: per wave, give a weapon (in hand or holstered) or melee item, refill ammo, heal to a set
  health, set armor; the endless last wave can run them on every repeat.
* Wave Kit, endless last wave: extra enemies per repeat up to a max, optional toughening per repeat, and the round
  number now counts up on every repeat (it stopped after the first). Regenerate the waves to get it.
* Mod Rules, Combat: damage to the player and damage to enemies, 0.25x-4x. Takedowns and scripted kills always kill.
* Game prop placeholders show the real prop's look-alike (its model with small textures) inside a faint outline of
  its size, instead of a coloured box. Takedown anchors have no model and stay boxes. Placeholders in scenes made
  with an older SDK switch over when the scene is opened. The models are editor-only and never go into a mod.
  Opening a scene also refreshes each placeholder's size outline from the catalog (some older sizes were wrong).

Install: Window > Package Manager > + > Install package from git URL: https://github.com/Attrito-M7-Productions/blackwood-mod-sdk.git#v0.18.7 (or the .tgz below).

## 0.18.6

First public release of the Blackwood Mod SDK: make wave mods for Blackwood in Unity 6000.5.3f1.

Install: Window > Package Manager > + > Install package from git URL...
https://github.com/Attrito-M7-Productions/blackwood-mod-sdk.git#v0.18.6

Or download com.blkwd.modsdk-0.18.6.tgz below and use Install package from tarball...

Start with the README and Blackwood Mod SDK > Creator Guide. License: Apache 2.0 for the SDK code, game content under LICENSE-GAME-CONTENT.md (see NOTICE).

