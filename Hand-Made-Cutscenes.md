# Hand-Made Cutscenes

This is how the game's own missions make their cutscenes: you work in Unity's **Timeline window**, and the
[Cutscene Kit](Cutscene-Kit) only sets the cutscene up and hooks it into the mission.

Use it when the kit's plan (shots, marks, steps) isn't enough: many cameras, cuts on the beat, props that move,
sounds, people who aren't enemies.

![The Cutscene Kit for a hand-made cutscene](images/cutscene-hand-made.png)

## Switch a cutscene to hand-made

1. Open **Blackwood Mod SDK > Cutscene Kit**.
2. Make a cutscene with **New**, or pick one the kit built in **Cutscene**.
3. Click **Make It By Hand In The Timeline**.

What you should see:

* What the kit built so far stays as your starting point.
* **Build** is now called **Set Up And Wire**. It adds the tracks the game needs if they're missing, sets the
  cutscene up and hooks it into the mission. **It never changes your tracks, clips or keys.**
* The kit shows the enemy list, **At The Playhead** tools, and **Back To The Kit's Plan**.

## Set it up

1. Pick what starts it under **Plays** (see [Cutscene Kit](Cutscene-Kit#what-starts-a-cutscene)).
2. Check the **Enemies** list. Before a wave, with **Enemies From The Wave** ticked, they are that wave's enemies.
3. Click **Set Up And Wire**.
4. Turn on **Preview With Stand-ins** and **Preview Through The Cameras**.
5. Click **Open Timeline**.

## Work in the Timeline window

The game knows these tracks by name. **Keep their names.**

| Track | What goes on it |
|---|---|
| **cameraTrack** | The shots (Cinemachine). |
| **AttackerTrack** | The player's animation clips. |
| **_GetXEnemy0**, **_GetXEnemy1**, ... | The enemies' animation clips, in the order of the kit's Enemies list. The kit shows which is which: *Enemy 1 (_GetXEnemy0)*. |
| **Subtitles** | The game's subtitle lines. |
| **Actions** | Moments where the game does something. |

Anything else Timeline has works too: audio, switching objects on and off, animating props.

### Cameras

1. Put the playhead where the shot should start.
2. Frame the Scene view.
3. Click **Add Camera From Scene View** in the kit.

It puts a camera on screen at the playhead for 3 seconds. Drag the shot's ends in the Timeline to change that.

To move a camera during its shot:

1. Select the camera.
2. Click the red record button on its **Move** track.
3. Move the playhead and move the camera. Repeat for each key.

### The player

1. Drag animation clips onto **AttackerTrack**.
   The game's are in the Project window under **Packages > Blackwood Mod SDK > Animations**.
   Or bring your own (below).
2. Select a clip and set where it plays in the Inspector (**Clip Transform Offsets**).

The player's clip positions are in the cutscene's space: the game puts the player under the cutscene object while it
plays.

### The enemies

1. Drag animation clips onto **_GetXEnemy0**, **_GetXEnemy1** and so on.
2. Set where each clip plays in the Inspector.

The enemies' clip positions are in world space.

### Subtitles

1. Add a clip on the **Subtitles** track.
2. Type its text in the Inspector.

### Actions

1. Put the playhead where it should happen.
2. In the kit, under **At The Playhead**, pick an action: an enemy shoots or dies, the player takes cover, hides the
   guns, the game's sound fades.
3. For an enemy action, set **Enemy** to the enemy's number.
4. Click **Add Action**.

### Your own animations

Any humanoid animation works, for example a Mixamo download.

1. Select the model in the Project window.
2. In the Inspector, open **Rig** and set **Animation Type** to **Humanoid**.
3. Click **Apply**.
4. Put the clip on the track (again, if it was already there).

If you skip this, nobody moves during the clip (`CUTSCENE_ANIM_NOT_HUMANOID`).

## Before you install

Click **Set Up And Wire** again:

* after you change the enemies or what starts the cutscene,
* before you install. It sets the skip point from the Timeline's length.

Then click **Build Mod And Install Into Game**.

## Stand-ins

**Preview With Stand-ins** puts white copies of the game's player and enemies on the cutscene's player and enemy
tracks, so you can scrub or play the Timeline with people in it.

* They're saved with the scene but tagged **EditorOnly**, so they're never put into your mod. The game uses the real
  player and enemies.
* They stay on after **Build** / **Set Up And Wire**.
* Click the button again to remove them.

Your own preview models on the player or enemy tracks: tag them **EditorOnly**, or they'd be put into the mod and
stand in the level (`CUTSCENE_PREVIEW_MODEL`).

## The preview camera

**Preview Through The Cameras** shows the cutscene the way the player will see it, through its own cameras.

1. Click **Preview Through The Cameras**. The **Game** tab opens.
2. Scrub or click Play in the Timeline window.
3. Watch the Game tab.

It adds a preview camera tagged **EditorOnly**, like the stand-ins, so it's never put into your mod.
Click the button again to remove it.

Your own cameras on the camera track must be EditorOnly too, or they render in the level (`CUTSCENE_PREVIEW_CAMERA`).

## Back to the kit's plan

**Back To The Kit's Plan** lets the kit build the cutscene again.
**The next Build replaces everything you made by hand.**
