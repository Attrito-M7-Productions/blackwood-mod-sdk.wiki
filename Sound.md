# Sound

Every sound in a mod plays through the game's sound mixer, so the player's volume sliders (Master, Effects, Music,
Dialogue) work on it. The SDK brings a copy of the game's mixer to route to.

Use your own clips. Mods can't use the game's own soundtrack.

## Add a sound

All of these are in **GameObject > Blackwood Mod SDK > Sound**. They come routed to the right mixer group.

| Item | Use it for | Mixer group |
|---|---|---|
| **Ambient Loop (3D)** | Wind, hum, crowd, rain: a loop heard near a spot. | AMB Environmental Loop |
| **Radio or Ambient Music (3D)** | Music from a radio or a speaker in the level. | AmbientMusic |
| **Sound Effect (3D)** | A one-off sound at a spot. | Effects |
| **Level Music (Mission Style)** | The level's music, like the game's missions (below). | Music |

1. Move the Scene view to where the sound should be.
2. Click the item.
3. Put your clip in the AudioSource's **Audio Clip** in the Inspector.

## Route sounds you already have

Every AudioSource must play through a group of the game's mixer.

1. Select the objects with AudioSources.
2. Click **Blackwood Mod SDK > Sound > Route Selected Sounds To...**.
3. Pick the group that matches the sound (ambience: *AMB Environmental Loop*; music: *Music*).

Don't route to a group above the volume sliders (`SOUND_TOP_GROUP`).

## Level music

Level music works like the game's missions: one music player with **stages** (for example *Calm* and *Combat*), and
the level switches between them.

1. Click **Blackwood Mod SDK > Sound > Add Level Music**.
   It adds a *Level Music* object to the scene and a stage asset in your mod's `Data/Music` folder, with two stages,
   *Calm* and *Combat*.
2. Select the stage asset in `Data/Music`.
3. For each stage, set:
   * **Clip**: your music.
   * **Loops**: on for music that repeats.
   * **Auto Advance To**: a stage to go to when a non-looping clip ends (optional).
   * **Fade In Duration**, **Volume**.
4. Click **Blackwood Mod SDK > Sound > Use Game Music Import Settings**, so the clips stream from disk like the game's
   music.

![The level music stages](images/level-music-stages.png)

Then pick when each stage plays:

* **In a wave mission:** the [Wave Kit](Wave-Kit) shows a **Music** column. Pick the stage each wave starts.
  *(keep)* leaves the current one playing. **Regenerate waves** wires it up.
* **Anywhere else:** any event can call **PlayStage** on *Level Music* with a stage name, the way the game's levels do.

Switching stages crossfades. A level has one music player. Stage names are case-sensitive.

**Music from a radio prop:** tick **Use Spatial Source** on a stage and put a 3D AudioSource on a separate object in
*Spatial Source*.

## Steam Audio (echoes and reverb)

The game uses Steam Audio for reflections and reverb. Without it your level's sounds play dry.

1. Click **Blackwood Mod SDK > Sound > Add Steam Audio to Scene**.
   It adds acoustic geometry to the level, a static mesh and a probe batch.
2. Click **Blackwood Mod SDK > Sound > Bake Steam Audio**.
   The reverb bake runs in the background. The Console says when it's done.

Bake again after you change the level.

Don't add your own Steam Audio package to the project. The SDK brings the game's (`STEAM_AUDIO_DUPLICATE`).

## Checks

| Message | What to do |
|---|---|
| `SOUND_NOT_ROUTED`, `SOUND_FOREIGN_MIXER` | Route every AudioSource to the game's mixer: **Sound > Route Selected Sounds To...**. |
| `SOUND_TOP_GROUP` | Route to the group that matches the sound, not above the volume sliders. |
| `NO_STEAM_AUDIO`, `STEAM_AUDIO_NOT_EXPORTED`, `REVERB_NOT_BAKED` | **Sound > Add Steam Audio to Scene**, then **Bake Steam Audio**. |
| `MUSIC_...` | See [Validator Messages](Validator-Messages#sound). |
