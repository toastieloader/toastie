# Changelog

## 1.8.3

- Korean loads when the game stores the language as "kr".
- The Shop entry is found again when the game rebuilds the main menu after a
  language change, so the Mods label follows the new language.

## 1.8.2

- The Mods label on the main menu, the Mods screen and mod panels now follow
  a language change at once, without a restart.

## 1.8.1

- Browse shows each mod's name and description in the language chosen in the
  game, instead of the English catalogue text.

## 1.8.0

- The Mods screen follows the language chosen in the game. All nine game
  languages are included, and the title bar shows which one is selected.
- Mods can carry `lang/<code>.json` for the same nine languages. Their title,
  description and UI text follow the game's choice, and an older loader is
  refused instead of loading a mod without its text.
- The Browse and Installed tags, the Filters panel and the tag list are
  translated too.

## 1.7.0

- Mod files are packed in a new container. A `.tfm` is a binary file now: no
  part of it can be read as text, and each part of a mod is sealed on its own.
  A file changed after it was built is still refused.
- Files packed by an earlier Toastie no longer load. Download the mod again
  from the mods list, or press Get on the Mods screen.

## 1.6.0

- Mod files are encrypted. A `.tfm` can no longer be opened as text, and a file
  that was changed after it was built is refused instead of loading. The name
  is still `.tfm`, and older unencrypted `.tfm` files keep working.

## 1.5.2

- Installed mods show their tags. A .tfm packed before tags existed has none
  of its own, so the catalogue's tags are used for it instead.
- A tag on a card is a label again. The count beside it, (+1) and so on, opens
  that mod's tags as a plain list; picking one filters by it.
- Tags sit next to the version on an installed mod's detail page.
- A mod's description is one line on a card. The full text stays on the mod
  page.
- The Filters popup reads tags for installed mods and no longer says there are
  none while the catalogue is still loading.

## 1.5.1

- Tags on every mod: a card shows its first tag and how many more it has, in
  Browse and on the Installed list.
- Click a tag on a card to show only mods with that tag.
- One **Filters** button on Installed and Browse. Its popup toggles tags and
  the On and Off states, where choosing one clears the other and choosing the
  active one shows everything again.

## 1.5.0

- Every mod gets a small button in the pause menu. It opens one popup with that
  mod's full controls, so no mod cards sit over the level and the left side of
  the pause menu stays clear.
- Rebindable keys for every mod, on the mod's Keybinds tab in the Mods screen.
- A small key hint strip during play. It follows the mods' state, so practice
  keys appear only while practice is on and frame-step keys only while frozen.
- A **Loader** tab in the Mods screen: hint visibility (off, game, pause or
  both), corner, one or two columns, size, only useful keys, pause-menu button
  side, status badges, MODS heading, wide popups and a reset.

## 1.4.0

- Mod pages render full Markdown: headings, bold, italic, bold italic,
  underline, strikethrough, inline and fenced code, links, blockquotes, nested
  and ordered lists, task lists and tables with aligned columns.
- Markdown is built with DOM nodes rather than injected HTML, so a mod's
  ABOUT.md cannot add markup to the loader.

## 1.3.0

- **Add a file** on the Mods screen: pick a `.tfm` from anywhere on the PC and
  Toastie checks it against the published mod list before saving it.
- A file that is not on the list says it is not officially tested and may be
  unsafe, with Trust and Cancel. Trust saves it, Cancel drops it.
- The packed text is checked before it is written, and the file is saved under
  the name the mod gives itself.

## 1.2.0

- A Restart button on the Mods screen, beside Back to menu: it starts the game
  again and loads a mod you have just installed, without closing the game by
  hand.
- Browse and the Installed list now say Press Restart, since the button is on
  the same screen.

## 1.0.0

- One exe: the launcher and the loader are compiled together, so there is no
  `Toastie.bat` and no folder of scripts to keep in place.
- Mods screen with search, All / On / Off chips, a page per mod, and a settings
  page per mod built from the mod's own schema.
- Mods can be disabled and uninstalled from the game; an uninstalled build stays
  gone until it is rebuilt.
- `@api` in a mod header: a launcher that is too old says so instead of
  half-loading the mod.
- `--dry-run` prints exactly what would load.
