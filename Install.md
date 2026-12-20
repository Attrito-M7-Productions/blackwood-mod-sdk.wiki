# Install

You set this up once. It takes about 15 minutes, most of it waiting for Unity.

## What you need

* **Windows**.
* **Unity 6000.5.3f1**. Exactly that version: mods built with any other version don't load.
* **Blackwood** on Steam, to test and publish your mod.

## 1. Get Unity 6000.5.3f1

1. Open **Unity Hub**.
2. Click **Installs**.
3. Click **Install Editor**.
4. Click the **Archive** tab.
5. Find **6000.5.3f1** and install it.

## 2. Make a project

1. In Unity Hub, click **New project**.
2. At the top, pick the editor version **6000.5.3f1**.
3. Pick the **3D** template.
4. Give the project a name and a folder, and click **Create project**.

Unity opens with an empty scene.
You don't need to pick HDRP: the SDK switches the project to the game's HDRP settings for you.

## 3. Add the SDK

Pick one of the two ways.

**From the release file (no Git needed)**

1. Download `com.blkwd.modsdk-<version>.tgz` from the
   [latest release](https://github.com/Attrito-M7-Productions/blackwood-mod-sdk/releases/latest).
2. In Unity, open **Window > Package Manager**.
3. Click the **+** at the top left.
4. Choose **Install package from tarball...**.
5. Pick the `.tgz` file you downloaded.

**From the Git URL (needs Git installed)**

1. In Unity, open **Window > Package Manager**.
2. Click the **+** at the top left.
3. Choose **Install package from git URL...**.
4. Paste `https://github.com/Attrito-M7-Productions/blackwood-mod-sdk.git` and click **Install**.
   To get one exact version, add `#v` and the version at the end, for example
   `https://github.com/Attrito-M7-Productions/blackwood-mod-sdk.git#v0.22.5`.

What you should see:

* The first install takes a while. Unity also installs the packages the SDK needs (HDRP, Timeline, Cinemachine, AI
  Navigation, Addressables).
* If Unity says the package is **unsigned** ("Missing Signature"), close the message. It's unsigned because it comes
  from us, not from the Asset Store.
* A new menu, **Blackwood Mod SDK**, appears at the top of Unity.

## 4. Set up the project

1. Click **Blackwood Mod SDK > Set Up Project (Layers, Tags, HDRP)**.

This gives the project the game's layers, tags, HDRP graphics settings, lighting presets, stage looks and sound mixer.
The Console lists what it changed.

Don't add your own copy of Steam Audio or Steamworks.NET to the project. The SDK brings the game's versions.

## Updating the SDK

1. Install the new version the same way (a new `.tgz`, or a new `#v<version>` at the end of the Git URL).
2. Run **Blackwood Mod SDK > Set Up Project (Layers, Tags, HDRP)** again.
3. Build your mod again and install it (see [Mod Manager](Mod-Manager)).

**Always run Set Up Project again after an SDK update.**

## Next

[Your First Hour](Your-First-Hour): open the example mod and play it in the game.
