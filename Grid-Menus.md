# Grid menus

The menus of the skin can be drawn as a **grid of icons**, like the list of the plugins,
instead of the list. This is a setting of enigma2, not of the skin:

**Menu > Setup > User Interface > Settings** (the screen *GUI settings*), **Menu style**

| Menu style | The menus are drawn as |
|---|---|
| *Standard* | the list of the skin, as always |
| *Horizontal* | the grid described here: the main menu and every sub menu |

The name *Horizontal* is enigma2's: the skin uses that setting for the grid. The setting
is only offered if the skin has a screen for it, which this one has.

## The grid

The grid is in the large window, like the list of the plugins:

* 3 rows of 7 tiles, 238 x 190 like the tiles of the plugin list. A tile is the icon (96 px) with the name of the entry under it, which
  wraps if it is long.
* The **description** of the selected entry is under the grid.
* The **page dots** at the bottom appear if a menu has more than 21 entries.
* The **selected tile** is the light grey pill of the lists, with the filled icon in the dark
  blue of the pill (`menu/<name>_selected.svg`, next to the outlined `<name>.svg`), like a
  selected row of the list.

| Key | |
|---|---|
| **Arrow keys** | move in the grid; LEFT and RIGHT go through the entries in reading order, from the end of a row to the start of the next |
| **OK** | opens the entry |
| **Number keys** | select the entry with that number, like in every menu |
| **EXIT** | goes up one level |

The other keys of a menu, such as the blue key that edits the menu (if the menu sort mode
is *user*), work as in the list.

The [Cockpit menu](Cockpit-Menu) has a grid screen of its own: two grids on two panels, 2 rows
of 7 tiles each, the bouquets and channels above and the other entries below, each with its page dots,
and no description line (CHANNEL UP / DOWN move between them, see
[The two lists](Cockpit-Menu#the-two-lists)).

## Icons

An entry takes its icon from `menuicons.ymlinc` by its key, the same icons as the list of
the menus (see [Cockpit menu](Cockpit-Menu#icons)). The menu hands in its icons at 48 px,
which is right for the list and too small for a tile, so the grid loads its own from the
same files at 96 px. An entry without an icon of its own gets the default icon.

## Which menus stay a list

The grid is used for every menu that enigma2 draws with the screen `MenuHorizontal`. The
long lists of the editors of the [cockpit menu](Cockpit-Menu) (the cockpit editor, the bouquet
editor and the button editor) are always drawn as lists.

## Requirements

The grid uses the renderer `COCGridListbox` of ComponentsCockpit, like the list of the
plugins of this skin: the plugin must be installed for the grid to work.

## Where it is

| | |
|---|---|
| Screen | `MenuHorizontal` in `skin.yml` (a `ScreenLarge` like the list of the plugins) |
| Body of the screen | `src/skin/default/screenpart_MenuGridBody.ymlinc` |
| Screen of the cockpit menu | `MenuHorizontal_cockpit` in `skin.yml`, body `screenpart_CockpitGridBody.ymlinc` (the two grids: `screenpart_CockpitGridList.ymlinc`) |
| Setting | `config.usage.menu_style` (`standard` or `horizontal`) in `/etc/enigma2/settings` |
