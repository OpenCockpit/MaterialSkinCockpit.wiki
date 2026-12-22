# Setting Up

## Switch the skin on

Install the skin, select **MaterialSkinCockpit** in the skin selector and restart the GUI.

## Choose between cards and the classic list

![The classic channel list](s2.jpg)

The classic list shows the channels as rows with logos, what is on now and a panel with the preview picture, the description and the next
programmes. It is the setting you start with. The cards (see [Choosing a Channel](Use-Case-Choosing-a-Channel)) show the channels as a row
over the live picture.

1. Open **MENU > Setup > System > Material skin setup**.
2. Set **Channel selection** to *Cards* or *Classic list*.
3. Restart the GUI when you are asked to. The change applies after the restart.

With the classic list the keys of the channel list are the normal OpenViX ones, and the colour keys (all, satellites, providers, favourites)
are named in the bottom line.

## Find your way through menus and settings

![The main menu](s4.jpg)

- **MENU** opens the main menu as a row of cards. The large title names the selected entry, and the line under it lists what is inside.

![A menu as a grid of icons](s5.jpg)

- The menus below it are grids of icons. The name of the menu and where you are stand at the top, and a line under the grid describes the
  selected entry. In **Setup** the first entry is **DVB Channels**, with the channel lists of
  [Choosing a Channel](Use-Case-Choosing-a-Channel#look-through-a-list-once).
- Settings screens show the settings as rows, with the help for the selected setting.

### Color buttons of the main menu

The four color keys of the remote work in the main menu as shortcuts. The bottom line names what each key opens, so you can jump to a menu
or a plugin from the main menu with one key press instead of walking through the cards.

| Key | Opens by default |
|---|---|
| Red | Standby & Restart |
| Green | JobCockpit |
| Yellow | The ViX menu (MENU > Setup > ViX) |
| Blue | Nothing. While the OpenViX setting "Menu sort mode" is *user*, blue keeps its normal job, **Edit menu** |

**Assign the keys.** Press **MENU** in the main menu: the screen *Main menu color buttons* has a line for each key. Press **OK** on a line to see
the list of everything it can open, or **LEFT** / **RIGHT** to step through it, and **Save** when you are done.

- **What can be assigned:** every entry of the menus (including *DVB Channels* of this skin) and every plugin of the plugin browser, the extensions
  menu and the ViX menu. In the list an entry shows the menus above it, for example *Plugins > Timeshift*. **Nothing** turns a key off.
- **The bottom line follows your choice:** its label is the name of what the key opens, and stays empty for a key with nothing assigned.
- **A plugin that is removed:** its key is kept and shown as *(not available)* in the editor, and opens nothing until the plugin is back.
- **EXIT** still closes the main menu. The keys only work in the main menu, not in the menus below it, and only while this skin is the active skin.

The [Menu map](Menu-Map) shows all menus in a diagram and where to find what.

The skin sets the OpenViX setting "Menu style" to *Horizontal* while it is active, and puts your old value back when you select another
skin.

## Go back to another skin

Select it in the skin selector. The skin puts back what it changed.
