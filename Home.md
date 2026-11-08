# MaterialSkinCockpit

A modern, dark skin for your OpenViX receiver, with a home screen that you set up for the way
you watch TV: your favourite bouquets and channels, and the menu entries and plugins that you
use every day, one key press away.

![The Cockpit: your bouquets and channels above, your menu entries and plugins below](s1.jpg)

## What it looks like

- **Dark and calm.** Dark grey surfaces, rounded panels, one soft blue for highlights, and the
  Roboto font. Colour is only used where it means something: the four colour-key labels at the
  bottom of a screen, and recording or status marks.
- **Easy to read.** Text has strong contrast against the background. The time is always in the
  top-right corner, and the colour keys say what they do in the footer.
- **The same everywhere.** About 300 screens share the look: the infobar, the channel list,
  the EPG, the movie list and player, timers, AutoTimer, EPG import, softcam info, TMDB and many
  plugins. A plugin screen does not look like a separate program.

## The Cockpit: your own home screen

When you press **MENU** you get the Cockpit instead of the long main menu. It is two grids of
icons:

- **Media, on top:** the TV bouquets and the single channels that you picked.
- **Menu and plugins, below:** the menu entries, plugins and extensions that you use most, for
  example *Timer* or *MovieCockpit*.

Move with the arrow keys; **CHANNEL UP** and **CHANNEL DOWN** jump between the two grids, and
the title tells you where you are. **OK** opens the tile: a plugin starts, a bouquet opens the
channel list on it, a channel is tuned.

The four **colour keys** are shortcuts: each one opens an item of your choice, and the footer
shows what it will open.

You make it your own with **MENU** inside the Cockpit. There you can choose bouquets and
channels (open a bouquet to pick single channels), menu entries and plugins, and what the
colour keys open. The **whole normal menu is still there**, as the first choice of the same
MENU key. The Cockpit remembers where you were, so it opens on the same tile next time. More in
[Cockpit menu](Cockpit-Menu).

If you prefer the classic list, set *Menu style* to *Standard* (Menu > Setup > User Interface >
Settings): the Cockpit and all menus are then plain lists.

## The screens you use every day

![The channel list: logos, what is on now and a side panel](s2.jpg)

**Channel list.** Logos, the programme that is on now with a progress bar, and a side panel
with a preview picture, the description and the next programmes. Four colour keys switch
between all channels, satellites, providers and favourites.

![The grid EPG: a time line with a marker for now](s3.jpg)

**Grid EPG.** A time line with the channel logos at the left, a red marker for the present time,
and colour keys for TMDB search, adding a timer, EPG search and AutoTimer.

**Menus as icon grids.** With *Menu style* set to *Horizontal*, every menu (not only the
Cockpit) is a grid of about 100 icons. See [Grid menus](Grid-Menus).

**Choice boxes.** The pop-ups in which you choose one of several answers are windows of the same
size every time. See [Choice boxes](Choice-Boxes).

## What you need

- **OpenViX.** The skin is made for OpenViX only, and for a Full HD (1920 x 1080) screen.
- **ComponentsCockpit.** This plugin provides the grids and is installed with the skin.
- **Language.** English, with a German translation of the Cockpit.

## Good to know

- A plugin that the skin has no screen for shows the default look.
- Choice boxes are all the same size: a short list leaves empty space in the window.

## Pages

| Page | Content |
|---|---|
| [Cockpit menu](Cockpit-Menu) | How the Cockpit works: the two lists, the keys, the colour keys, choosing your bouquets, channels, menu entries and plugins, where it is stored, how to switch it off |
| [Grid menus](Grid-Menus) | The menus as a grid of icons: the setting *Menu style*, the tiles, the keys, the icons |
| [Choice boxes](Choice-Boxes) | The choice boxes as a window of a fixed size: the size, the layout, the screens |
| [Colour concept](Colour-Concept) | The dark theme: the colours and their roles, contrast, rules for new screens, and how to change the theme |

## For developers

- The skin is based on the E2-DarkOS skin by DimitarCC. It was refactored with Claude Code to use
  [SkinForge](https://github.com/OpenCockpit/SkinForge)'s hierarchical model: shared screen parts
  that are included and placed by relative positioning, and colours, fonts and corner radii that are
  defined once.
- The skin sources are SkinForge YAML: `skin.yml` includes the `*.ymlinc` files of
  `src/skin/default/`, which `ymlcompile` compiles to the `skin.xml` that Enigma2 loads. See the
  [SkinForge wiki](https://github.com/OpenCockpit/SkinForge/wiki) for the language and the tools.
- The text is set in Roboto, the menu icons are [Material Symbols](https://fonts.google.com/icons)
  (Apache 2.0).
