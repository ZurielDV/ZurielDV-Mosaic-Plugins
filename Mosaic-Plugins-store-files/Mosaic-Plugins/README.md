# Mosaic Plugin Store

This is the Mosaic Plugin Store. Every plugin in the `plugins` folder shows up in Mosaic under **Plugins > Browse > Mosaic Plugin Store**, for everyone who uses Mosaic.

Plugins are made in Moplug, the plugin maker built into Mosaic. They are built from Mosaic's own blocks, so a plugin can only do what those blocks allow: post in a Mo-Share room, show a notification, add a task or a note, play a sound, offer to open a web page, copy some text, put a card on the Dashboard or change Mosaic's colours. A plugin cannot run programs, read files or see passwords.

## How a plugin gets in

Someone makes a plugin in Moplug, saves it with **Save as File** and sends you the `.mosaicplugin` file (Moplug's Publish button points them to the Mosaic Discord for this).

Before you add it:

1. Open Mosaic and go to **Plugins > Install from file**, then pick the file.
2. Read the dialog that opens. It lists everything the plugin does, in plain words, and what it will be able to do. If Mosaic finds a problem with the file, it says so there and will not install it.
3. Ask yourself whether the plugin does what its name and description say, and nothing else. Watch for posts that read like adverts or scams, and for web pages you would not open yourself.
4. If you are happy, press **Cancel** (or install it to try it out), then upload the file into the `plugins` folder here.

Mosaic checks the store again every ten minutes, and the refresh button on the Browse page checks straight away.

## Updating a plugin

Upload the new file over the old one, keeping the same file name. A plugin keeps the same `id` from one version to the next, and people who installed it see **Update to x.y.z** on its card. Their settings are kept.

If two files in the folder share an `id`, Mosaic shows the one with the higher version.

## Taking a plugin down

Delete its file. It disappears from Browse. People who already installed it keep their copy until they remove it, so if a plugin turns out to be harmful, say so in the Discord as well.

## The rules Mosaic follows

- Only files ending in `.mosaicplugin` or `.json`, directly inside `plugins`, are read.
- Each file can be up to 64 KB, and the store can hold up to 200 plugins.
- A file that fails Mosaic's checks is left out, and Browse notes how many were left out.
- Each plugin needs its own `id`. Moplug gives every new plugin one, and "Copy to Moplug" gives a copied plugin a new one.

## The starter plugins

| File | What it does |
| --- | --- |
| `done-cheer.mosaicplugin` | Plays a sound and says well done when a task moves to Done. |
| `stand-up-reminder.mosaicplugin` | Asks a Mo-Share room what everyone is working on, every weekday, and answers `/standup`. |
| `urgent-bell.mosaicplugin` | Rings when someone else mentions "urgent", "asap" or "deadline" in one of your rooms. |
| `focus-card.mosaicplugin` | Puts a focus reminder on the Dashboard and turns Mosaic's highlights pink. |

Mosaic is free software under the GNU General Public License, version 3 or later. Join the community on Discord: https://discord.gg/QDqZAgAvj
