# Mod Manager

The Mod Manager is where you make a mod, check it, build it, install it into the game and publish it.

Open it with **Blackwood Mod SDK > Mod Manager**.

![The Mod Manager](images/mod-manager.png)

## What's in the window

| Part | What it does |
|---|---|
| Top line | The SDK version, the game version and mod API it builds for, and the Unity version. |
| **New Mod...** | Makes a new mod (below). |
| **Refresh** | Reads the list of mods in the project again. |
| **Guide** | Opens the Creator Guide. |
| **Mods** | Every mod in this project. Click one to select it. Every button below works on the selected mod. |
| **Edit definition** | Selects the mod definition, so the Inspector shows it. |
| **Rules** | Opens [Mod Rules](Mod-Rules) for this mod. |
| **Validate** | Checks the mod and lists problems under the buttons. |
| **Build** | Validates, then builds the mod into `BuiltMods/<id>/` in your project folder, with a zip next to it. |
| **Game Mods folder** | The game's Mods folder. Set it once with **...** (see [Your First Hour](Your-First-Hour#3-put-it-into-the-game)). |
| **Build and install into game** | Builds, then copies the mod into the Mods folder. |
| **Show built folder**, **Show zip** | Open the built files in File Explorer (after a build). |
| **Steam Workshop** | Publishing. See [Publishing to the Workshop](Publishing-to-the-Workshop). |

## Make a new mod

1. Click **Blackwood Mod SDK > New Mod...** (or **New Mod...** in the Mod Manager).
2. **Mod id**: a short id, for example `my_first_mod`. 3-32 characters: lowercase letters, digits, `-` and `_`.
   You can't change it after you publish.
3. **Display name**: the name players see.
4. **Author**: your name.
5. Leave **Create entry scene** ticked.
6. Click **Create**.

![New Mod](images/new-mod.png)

What you should see:

* A new folder `Assets/Mods/<id>/` with `Scenes`, `Prefabs`, `Data`, `Art` and `Audio` folders.
* A level scene `Scenes/<id>_main.unity`, open, with `Level` and `Encounters` in the Hierarchy.
* The mod definition `<id>.moddef.asset`, selected in the Inspector.

Everything inside `Assets/Mods/<id>/` is your mod. Keep your models, materials, textures and sounds in it.

**Tip:** the example mod is a good place to copy parts from. To start from it, duplicate its folder into
`Assets/Mods/`, rename the definition and give it a new **Mod Id**.

## The mod definition

Click **Edit definition** in the Mod Manager to see it in the Inspector.

![The mod definition in the Inspector](images/mod-definition.png)

| Field | What to put |
|---|---|
| **Mod Id** | Unique, 3-32 characters: lowercase letters, digits, `-`, `_`. Never change it after publishing. |
| **Display Name** | What players see. |
| **Version** | `1.0.0` style. Raise it with every update. |
| **Author** | Your name. |
| **Description** | What players see on the card and the Workshop page. You can use `<b>bold</b>` and `<i>italic</i>`. |
| **Category** | Where the game lists it: Custom Missions, Wave Based Missions, Maps or Others. *Auto* picks for you. Time trials and drift events get their own category by themselves. |
| **Preview Image** | The card image in the game and on the Workshop: a 16:9 PNG or JPG, 1 MB or smaller. Keep it **outside** the mod folder. |
| **Min Game Version**, **Max Game Version** | Leave empty unless you know your mod only works with some game versions. |
| **Entry Scene** | The level the game opens. Empty for a content-only mod. |
| **Dependencies** | Other mods this one needs. Usually empty. |
| **Workshop Id**, **Workshop Visibility** | Filled in by publishing. See [Publishing to the Workshop](Publishing-to-the-Workshop). |

## Validate

1. Select your mod in the **Mods** list.
2. Click **Validate**.

![Validator messages in the Mod Manager](images/mod-manager-messages.png)

* **Errors** (red) stop the build.
* **Warnings** (yellow) build, but something won't work as you expect in the game.
* **Info** is advice.
* Click a message to select the object it's about.
* Click **?** next to a message to read about it in the Creator Guide.

Every message is on [Validator Messages](Validator-Messages).

## Build and install

1. Close the game.
2. Select your mod in the **Mods** list.
3. Click **Build and install into game**.

What you should see: **Installed**, with the folder the mod went into. Then start the game.
See [Testing in the Game](Testing-in-the-Game) if the game doesn't show your change.
