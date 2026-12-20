# Publishing to the Workshop

You publish from the [Mod Manager](Mod-Manager). It validates, builds and uploads the mod.

## Before you publish

* Test the mod in the game ([Testing in the Game](Testing-in-the-Game)).
* Bake the lighting with **Lighting > Use Final Settings (release quality)** ([Look and Lighting](Look-and-Lighting#3-bake)).
* Set a **Preview Image** on the mod definition: a 16:9 PNG or JPG, 1 MB or smaller, **outside** the mod folder.
* Fill in **Display Name**, **Author** and **Description**.
* Steam must be running, logged in with the account that owns Blackwood.

## First publish

1. Select the mod definition (**Edit definition** in the Mod Manager).
2. Set **Workshop Visibility**. The default is **Private**: only you see it while you check it.
3. In the Mod Manager, select your mod in the **Mods** list.
4. Under **Steam Workshop**, type a **Change note** (optional).
5. Click **Publish to Workshop**.
6. Confirm.

What you should see: a message that it's published, with the item id. The id is saved on the mod definition
(**Workshop Id**).

7. Click **Open item page** to check it on Steam.
8. When you're happy, set it to **Public** on the item page.

It uploads: the name, description, preview image, category, change note and the built mod.

## The Steam Workshop agreement

If Steam asks you to accept the **Steam Workshop agreement**, do it. The Mod Manager's
**Open the Steam Workshop agreement** button opens it. Until you accept, nobody else can see your item.

## Update a published mod

1. Raise the **Version** on the mod definition (for example `1.0.0` to `1.0.1`).
2. In the Mod Manager, type a **Change note**.
3. Click **Update on Workshop**.

Good to know:

* **Visibility** is only set on the first publish. Change it on the item page after that.
* To publish a copy as a brand new item, clear **Workshop Id** on the definition first.
* Never change the **Mod Id** of a published mod.

## When the game updates

Every mod records the game version and mod API level it was built for. After a game update:

* Most mods keep working without changes.
* If the game changed something your mod uses, the game shows *"Made for an older version of Blackwood ... rebuild it
  with the current Mod SDK"*. Then:
  1. Update the SDK ([Install: Updating the SDK](Install#updating-the-sdk)).
  2. Run **Set Up Project** again.
  3. Build, test, and click **Update on Workshop**.
* A mod built with a newer SDK than the player's game asks the player to update the game.
