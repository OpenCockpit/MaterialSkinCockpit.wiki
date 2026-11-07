# Favorites menu

With this skin the **MENU** key opens a menu of your own favorites instead of the main
menu. A favorite is any entry of the menu tree, a plugin of the plugin list or an entry of
<<<<<<< HEAD
the extensions menu. The whole tree, the main menu as before, is the first choice of the
**MENU** key in the favorites menu, so nothing is out of reach. A new installation starts
with *Timers* and *MovieCockpit*.

The favorites menu is a normal enigma2 menu, drawn by the skin like all others: as the
grid of icons (see [Grid menus](Grid-Menus)) if *Menu style* (Menu > Setup > User Interface > Settings) is *Horizontal*, as the list
otherwise. It asks for the PIN of the main menu if the parental control protects it.
=======
the extensions menu. The last tile, **Menu**, opens the whole tree as before, so nothing
is out of reach.

The favorites menu is a normal enigma2 menu, drawn by the skin like all others.
>>>>>>> d21033f49bbb16fc43967d76a909218a3d4b6b50

## Using it

| Key | In the favorites menu | In the editors |
|---|---|---|
| **OK** | opens the favorite | favorites editor: adds / removes the selected entry, a menu as well; button editor: chooses the favorite of the button |
| **RIGHT** | | favorites editor: opens the selected menu |
| **Red, green, yellow, blue** | opens the favorite assigned to the button (see below) | favorites editor: **yellow** does the same as OK |
| **MENU** | opens a choice: **Menu** (the main menu), **Favorites Editor**, **Button Editor** | closes the editor |
| **PREVIOUS** / **NEXT** | moves the selected favorite up / down | |
| **EXIT** | closes the favorites | goes up one level |

PREVIOUS and NEXT are the keys that move an entry in the list of the plugins, and they
work the same way: the first favorite moved up goes to the end, the last one moved down
goes to the start.

With no favorites the screen is empty; press **MENU** and choose the editor to add some.
With a single favorite the screen still waits for you, it does not open that favorite at
once, so the choice of the MENU key can always be reached.

## The cursor

The favorites menu opens with the cursor on the favorite it was on the last time: when
you leave the favorites, or open an entry, the position is saved. It is saved as the path
of the favorite, not as a number, so it still finds the favorite after you have moved or
removed others; if the favorite is gone the cursor starts at the top. After one of the
editors closes, the cursor is back on the favorite it was on (if you removed that one,
the next favorite takes its place).

## The colour buttons

Each of the four colour keys can open one of your favorites straight from the favorites
menu. The footer shows the name of the favorite next to the key; a key without a favorite
shows nothing and does nothing. Press **MENU** and choose **Button Editor**: it has a row
for each key, **OK** on a row shows your favorites, and *None* takes the assignment away.
The assignments are kept in `config.plugins.materialskincockpit.favorites_buttons`:

```
config.plugins.materialskincockpit.favorites_buttons={"red": "timermenu", "blue": "plugin:moviecockpit"}
```

The favorites themselves are changed in the favorites editor (**MENU**, *Favorites Editor*).
If you remove a favorite there, the colour keys that opened it are cleared as well, so a
key never opens an entry that is not a favorite any more.

## The favorites editor

The editor shows the menu tree **level by level**, so an entry is picked in the menu it
belongs to: there are several *Settings*, *Network* or *Plugins* in the tree, and each
is in its own menu. A row is marked `[x]` if it is a favorite and `[   ]` if it is not;
a menu ends in `>`. **OK** (or yellow) switches the mark of the selected row, a menu as
well: to remove *Timers* from the favorites, put the cursor on the row *Timers* and press
OK. **RIGHT** opens a menu, to pick an entry in it.

At the end of the first level are two menus that are not part of the tree:

* **Plugin list**: the plugins of the plugin list (MovieCockpit, ...)
* **Extensions**: the plugins of the extensions menu (the blue key of the infobar)

These two have no path of their own, so OK opens them. The entries that a plugin adds to
a menu of the tree are shown in that menu. A change is saved at once.

The editors are always drawn as lists, also if *Menu style* is *Horizontal*: their menus
are long.

## Where the favorites are stored

In `config.plugins.materialskincockpit.favorites` of `/etc/enigma2/settings`, a list in
the order of the menu:

```
config.plugins.materialskincockpit.favorites=["timermenu", "plugin:moviecockpit"]
```

The cursor position of the favorites menu is in `config.plugins.materialskincockpit.favorites_last`,
the path of the favorite that it was on (for example `favorites_last=plugin:moviecockpit`).

| Entry | Meaning |
|---|---|
| `timermenu`, `setup/system/skin_setup` | the keys of `menu.xml`, from the main menu down |
| `setup/my_plugin` | a plugin that adds `my_plugin` to the menu `setup` |
| `plugin:<id>` | a plugin of the plugin list |
| `extension:<id>` | a plugin of the extensions menu |

The `<id>` is the name of the plugin in lower case, with `_` for the blanks
(*MovieCockpit* is `moviecockpit`). A favorite that is not there, a plugin that was
removed for example, is skipped and comes back when the plugin does.

## Icons

The tiles of the grid (see [Grid menus](Grid-Menus)) take their icon from `menuicons.ymlinc` by the key of the entry.
A plugin can have a menu icon with its id; the skin has one for `moviecockpit`, and
`favorites` for the menu itself. A plugin without
one gets the puzzle piece (the menu icon `plugin`), not the question mark of a missing icon.
The icons are the Material Symbols of the menu (`menu/<name>.svg`, with a
`<name>_selected.svg`).

## Switching it off

It is always on with this skin; there is no setup entry. To get the main menu on the
MENU key again, stop enigma2 and add this to `/etc/enigma2/settings`:

```
config.plugins.materialskincockpit.favorites_menu=false
```

The main menu is also opened if the favorites cannot be opened for any reason, and with
any other skin.

## How it works

`src/FavoritesMenu.py` replaces `InfoBarMenu.mainMenu` when the plugin starts. The favorites
menu and the editor are `Screens.Menu.Menu`, and the entries are made by the same
`Menu.addItem` and `Menu.addMenu` as in every menu, so the conditions of `menu.xml`
(`requires`, `conditional`, the setup level), the translations, the icons and the
actions are the same ones. See `docs/skin-structure.md` in the sources.
