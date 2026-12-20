# Cutscene Kit

The Cutscene Kit makes cutscenes the way the game's own levels do: camera shots, enemies walking in and taunting,
the player walking into place, a title and subtitles.

There are two ways to make one:

* **With the kit's plan** (this page): you set shots, marks and animations in the kit, and it builds the Timeline for you.
* **By hand in the Timeline window**, like the game's own missions: see [Hand-Made Cutscenes](Hand-Made-Cutscenes).

For time trials, see [Race cutscenes](#race-cutscenes) at the bottom.

## What starts a cutscene

**Plays** in the kit sets what starts it:

| Plays | When it plays |
|---|---|
| **Before A Wave** | The **intro** plays when the mission starts, before wave 1. Others play when the wave before theirs is cleared, like reinforcements arriving before wave 4. Its enemies **are** that wave: when the cutscene ends they start fighting from where they stand. |
| **When The Last Wave Is Cleared** | The mission's outro. The mission ends when it's over. (Not with an endless last wave: that wave never ends.) |
| **When The Player Enters An Area** | Once, when the player walks into the **Trigger Area** box under the cutscene. Move and size the box in the Scene view. |
| **Nothing (I Call It Myself)** | Call the cutscene's **Play Cinematic Sequence** from your own event. |

## Open the kit

1. Open your level scene. It needs waves from the [Wave Kit](Wave-Kit) for a before-wave cutscene.
2. Click **Blackwood Mod SDK > Cutscene Kit**.
3. Dock it next to the Scene view. Keep it open the whole time.

![The Cutscene Kit, top half](images/cutscene-kit.png)

## 1. Make the cutscene

1. Click **New**.
   A new object named **Intro Cutscene** appears in the Hierarchy. The first cutscene is always the intro.
2. **Plays** is **Before A Wave** and **Before Wave** is 1. For a cutscene before a later wave, type that wave's number.

To rename a cutscene: right-click it in the Hierarchy and choose **Rename**.

To get rid of a cutscene: pick it in **Cutscene** at the top of the kit and click **Delete**.
Don't delete it in the Hierarchy: the kit's Delete also gives the wave its normal start back.

## 2. Add the shots

A **shot** is one camera. It glides from a **start view** to an **end view** over its **Duration**.
You set both views by moving the Scene view, then clicking a button.

Add all your shots first, then set their ends.

1. A new cutscene already has **Shot 1**. Fly the Scene view to where Shot 1 starts.
2. Click **Start = Scene View** on Shot 1.
3. For each more shot: fly to where it starts and click **Add Shot From Scene View** (under the shots).
4. Now give each shot except the last its end view: fly to where it should end and click **End = Scene View** on that
   shot. Until you do, the shot holds still.
5. Type each shot's **Duration** in seconds.

Good to know:

* **Look From Start** and **Look From End** move the Scene view back to a shot's view, so you can check or change it.
* **Start = Scene View** replaces a shot's start view.
* **x** removes a shot.
* **The last shot's end is set for you.** The kit shows *End: the game camera (automatic)*: the camera ends exactly
  where the gameplay camera will be (behind the player's right shoulder), so there's no jump when play starts.
  Start the last shot somewhere behind the player. To set the end yourself, untick **End On The Game Camera**.
* **From The Shot Before** sets how a shot follows the one before: *Blend* glides, *Fade* dips to black, *Cut* cuts.
  *Auto* glides when the two cameras are close and fades when they're far apart (the kit shows which in brackets).
* **Field Of View**: the camera's zoom. Lower is more zoomed in.
* **Fade In From Black** starts the whole cutscene from black.

## 3. Move the player (optional)

With nothing set, the player stands at the cutscene's spot in the gameplay pose, gun out.
The cutscene's spot is the cutscene object's position. The Player Start is a good place.

**One animation:** pick it in **Animation** (idle, walk, sprint, a few more), or set **Or Your Own Clip**.

**Several things one after another:**

1. Click **Add Player Step** once per step.
2. Pick each step's **Animation**.
3. Drag each step's blue mark in the Scene view. The marks are labelled *Player 1*, *Player 2* and so on.

How steps work:

* The first step starts at the cutscene object's position, facing the way it faces.
* A **walk** or **sprint** walks the player in a straight line to the step's mark.
* An **idle** (or another standing animation) plays where the player stands, turned to face the mark, for the step's
  **Seconds**.
* After the last step the player stands on its mark until the cutscene ends.
  A ring marked *Player ends here* shows where gameplay starts.
* Tick **Hide The Gun** on a step where holding a gun would look wrong. The gun comes back at the end.

In a cutscene before a later wave, the player is wherever they were when the last wave was cleared.
With no animation they stay there (so pick shots that don't need them). With an animation or steps, they're moved to
the cutscene's spot first.

## 4. Set up the enemies

![The Cutscene Kit, bottom half: player, enemies, title, buttons](images/cutscene-kit-bottom.png)

With **Enemies From The Wave** ticked, the cutscene uses that wave's enemies: the same types, guns and number as in
the Wave Kit. If you change the waves later, the cutscene follows.

Each enemy has two marks in the Scene view: **red** where it starts and **green** where it ends. Drag them.

![Enemy marks in the Scene view](images/cutscene-scene.png)

For each enemy:

* **Starts At (s)**: how many seconds into the cutscene it starts walking.
* **Walk**: how it walks from red to green (gun up, gun down, fists up).
* **Then**: what it does when it arrives (aim, taunt, back off).
* **Face Player**: it turns to the player when it arrives.

The kit warns you when a walk goes into a wall.

**Your own animations:** in **Walk** or **Then**, pick *(your own clip)*, then set **Or Your Own Walk** /
**Or Your Own Clip**. Any humanoid animation works: import its model with **Rig > Animation Type** set to
**Humanoid** (a Mixamo download is fine). A walk needs root motion.

## 5. Title and subtitles (optional)

Open **Title and subtitles**:

* **Title**: the big title.
* **Under The Title**: a smaller line under it.
* **Title Start**, **Title Duration**: when it shows, in seconds.
* **Title Size**, **Title Height**: how big and where.
* **Subtitles**: lines with a start time.

## 6. Build it and check the length

1. Click **Build**.
   It makes the cameras and the timeline, and hooks the cutscene into its wave.
2. Look at **Length**. The cutscene is exactly as long as its shots added together.
   If the player, the enemies, the title or subtitles need longer, a yellow warning says by how much.
   Click **Make The Last Shot Longer**, then **Build** again.
3. Click **Open Timeline** and drag the white playhead to preview it in the Scene view.
   Change things in the kit, not in the Timeline: Build remakes the timeline from the kit's plan.
4. Turn on **Preview With Stand-ins** to see the player and enemies while you scrub or play the Timeline.
   See [stand-ins](Hand-Made-Cutscenes#stand-ins).
5. Turn on **Preview Through The Cameras** to see the cutscene through its own cameras in the **Game** tab.
   See [the preview camera](Hand-Made-Cutscenes#the-preview-camera).

## 7. See it in the game

**Build** only changes your scene. To play it in the game:

1. Close the game.
2. Click **Build Mod And Install Into Game** in the kit. It saves the scene, builds the mod and installs it.
3. Start the game and play the mod.

## More options

| Option | What it does |
|---|---|
| **Skippable** | Players can hold a button to skip it. |
| **Camera Hand-over** | Turns the player's camera to match the last shot when the cutscene ends. |
| **Turn The Player Too** | Turns the player with the camera. |
| **Enemies From The Wave** | Uses that wave's enemies (above). |

Good to know:

* The kit's plan is saved next to its timeline as `<name>.cutscene.asset`. It's for the editor only and isn't packed
  into the mod.
* After you change the waves in the Wave Kit, before-wave cutscenes update by themselves. If there are fewer waves
  now, the validator tells you which cutscene points at a wave that's gone.
* The endless last wave can have a cutscene before its first round, but it can't take the cutscene's enemies.
* People who aren't enemies (bystanders, a contact) aren't in the kit yet. Place your own humanoid model and animate
  it in the Timeline yourself, and tag it **EditorOnly** if it's only for preview.
* The SDK comes with a short list of the game's animations in `Packages/com.blkwd.modsdk/Animations`. They work on
  the player, the game's enemies and any humanoid model.

## Race cutscenes

In a level with a [time trial track](Race-Kit-Time-Trials), the kit shows **New Race Intro** and **New Finish**
instead of **New**.

* **Race intro** plays once the player is in the car, before the countdown.
  **Shots: Fly Over The Track** makes a flight along the track that ends behind the car.
  With **End On The Car Camera**, the last shot ends exactly where the driving camera is.
* **Finish** plays when the car crosses the finish line, before the results.
  The game moves the cutscene object onto the car where it stopped, so frame the shots around the cutscene object.
  **Shots: Around The Car** makes three shots to start from.
* The player stays in the car. There are no enemies or player animations.
* One intro and one finish per track. **Build** connects them to the track.
* Restarting the race doesn't play the intro again.

## Checks

The cutscene messages (`CUTSCENE_...`) are on [Validator Messages](Validator-Messages#cutscenes).
Most are fixed by clicking **Build** in the kit.
