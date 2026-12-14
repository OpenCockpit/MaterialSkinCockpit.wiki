# MaterialSkinCockpit

A modern, dark skin for your OpenViX receiver: menus as grids of icons, a channel list with
logos and previews, and one look on every screen.

## What it looks like

- **Dark and calm.** Dark grey surfaces, rounded panels, one soft blue for highlights, and the
  Roboto font. Colour is only used where it means something: the four colour-key labels at the
  bottom of a screen, and recording or status marks.
- **Easy to read.** Text has strong contrast against the background. The time is always in the
  top-right corner, and the colour keys say what they do in the footer.
- **The same everywhere.** About 300 screens share the look: the infobar, the channel list,
  the EPG, the movie list and player, timers, AutoTimer, EPG import, softcam info, TMDB and many
  plugins. A plugin screen does not look like a separate program.

## The menus

**MENU** opens the main menu as a grid of icons, and every menu below it is a grid as well. The
skin brings the icons for the entries. It sets *Menu style* to *Horizontal* when you select it, and
puts your own setting back when you select another skin.

![The main menu as a grid of icons](s4.jpg)

![The settings menu as a grid of icons](s5.jpg)

## Screens you use every day

![The channel list: logos, what is on now and a side panel](s2.jpg)

**Channel list.** Logos, the programme that is on now with a progress bar, and a side panel
with a preview picture, the description and the next programmes. Four colour keys switch
between all channels, satellites, providers and favourites.

![The channel selection as a carousel: genres above, the channels as tiles](s6.jpg)

**Channel selection, carousel.** The channels are tiles in a row, with a row of genres above
them that you can filter by, and the description of the selected channel below. It remembers the
genre and the channel of every bouquet.

![The grid EPG: a time line with a marker for now](s3.jpg)

**Grid EPG.** A time line with the channel logos at the left, a red marker for the present time,
and colour keys for TMDB search, adding a timer, EPG search and AutoTimer.

## Pages

| Page | Content |
|---|---|
| [Channel selection](Channel-Selection) | The carousel channel selection: the genres, the tiles, the keys, how it remembers the last genre and channel, how to switch it on |
| [Menu tree](Menu-Tree) | All screens of the skin in a tree: the menus, the screens of watching TV, the plugins, the wizards and the dialogs, with the name of the skin screen that draws each |
| [Colour concept](Colour-Concept) | The dark theme: the colours and their roles, contrast, rules for new screens, and how to change the theme |

## For developers

- The skin is based on the E2-DarkOS skin by DimitarCC. It was refactored with Claude Code to use
  [SkinMosaic](https://github.com/OpenCockpit/SkinMosaic)'s hierarchical model: shared screen parts
  that are included and placed by relative positioning, and colours, fonts and corner radii that are
  defined once.
- The skin sources are written in Mosaic, the language of SkinMosaic: `skin.yml` includes the `*.yml` files of
  `src/skin/default/`, which `ymlcompile` compiles to the `skin.xml` that Enigma2 loads. See the
  [SkinMosaic wiki](https://github.com/OpenCockpit/SkinMosaic/wiki) for the language and the tools.
- The skin implements Google's material style 3 with menu icons from [Material Symbols](https://fonts.google.com/icons)
  (Apache 2.0).
