<p align="center"><img src="assets/toastie-320.png" alt="Toastie" width="180"></p>

# Toastie

A mod loader for Toast Flipper.

The easy way is the [setup program](https://github.com/toastieloader/installer/releases/latest/download/ToastieSetup.exe):
it puts the loader in `%LOCALAPPDATA%\Toastie\loader`, adds a shortcut, and can
install the CLI in a `cli` folder beside it.

You can also use `Toastie.exe` from here on its own. Put it in a folder, put your
mods next to it, and start the game from there. Either way your game files are
never changed, so starting Toast Flipper from Steam is still the normal game.

## How to use it

1. Close Toast Flipper if it is open.
2. Put `Toastie.exe` in a folder of its own, for example `C:\Games\Toastie`.
3. Put the mods you want in the `mods` folder next to it.
4. Run `Toastie.exe`.

Right click **Shop** on the title screen and the label becomes **Mods**. Left
click it to open the list. Right click again to put the shop back.

## The Mods screen

One row for each mod you have, with its icon, its name, its first tag and a
count for the rest. The count opens every tag on that mod as a plain list, and
picking one shows only mods with that tag. There is a search box and a
**Filters** button. The popup behind it toggles tags and the On and Off states:
choosing one state clears the other, and choosing the one already on shows
everything again.

**Add a file** takes a `.tfm` from anywhere on your PC. It is checked against
the published mod list first: a file that is on the list is saved straight into
the mods folder, and anything else says it is not officially tested and may be
unsafe, with **Trust** and **Cancel**.

Open a mod and its tags sit next to the version, above its About page, its
Changelog, and buttons to turn it off
or remove it. Mods that have settings get a gear button, which opens a page of
switches and sliders for that mod. Mods with keys get a Keybinds tab where any
key can be swapped for another.

The screen follows the language chosen in the game (Settings > Language). It
ships with all nine game languages — English, French, Italian, German, Spanish,
Simplified Chinese, Japanese, Korean and Brazilian Portuguese — and the title
bar shows the current one. Mods carry their own translations, so a mod's title,
description and controls use the same language.

The **Loader** tab holds the loader's own settings: where the gameplay key
hints appear (off, in game, in the pause menu or both), which corner, one or two
columns, their size, whether only useful keys are listed, which side of the
pause menu holds the mod buttons, their status badges and heading, wide popups,
and a reset.

**Restart** sits at the bottom beside Back to menu. It starts the game again, so
a mod you have just installed from Browse is loaded without closing the game by
hand.

## In a level

Every mod has one small button on the right of the pause menu. Click it to open
that mod's popup with all of its controls; nothing is drawn over the level.

The keys a mod can use are listed at the bottom left while you play. Hints only
show the keys that do something right now: for example, F8 stays visible with
practice off, while F9 and F10 join it once practice is on.

## Options

```
Toastie.exe                      start with the mods in the mods folder
Toastie.exe --exe "D:\...\Toast Flipper.exe"
Toastie.exe --mods "D:\my mods"
Toastie.exe --dry-run            show what would load, without starting the game
```

Toastie finds the usual Steam copy of the game by itself. If yours is somewhere
else, pass `--exe`, or save this as `toastie.config.json` next to `Toastie.exe`:

```json
{ "gameExe": "D:\\SteamLibrary\\steamapps\\common\\Toast Flipper\\Toast Flipper.exe" }
```

## Turning it off

Delete the folder. Your mods are inside it, so they go too. There is nothing
else on your PC to clean up.

## Making mods

Get the [Toastie CLI](https://github.com/toastieloader/cli/releases) and run
`toastie create my-mod`. The [mod docs](https://toastieloader.github.io/docs/mod-api.html)
explain the rest.

## Licence

The launcher is closed source, but free to use. You can share links to the
official releases. See [LICENSE](LICENSE).
