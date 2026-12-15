# MaterialSkinCockpit

A modern, dark skin for your OpenViX receiver: menus as cards and grids of icons, a channel list as cards
or with logos and previews, and one look on every screen.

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

**MENU** opens the main menu as a row of cards over the picture, and every menu below it is a grid of icons. The
skin brings the icons for the entries. It sets *Menu style* to *Horizontal* when you select it, and
puts your own setting back when you select another skin.

![The main menu as a row of cards](s4.jpg)

![The settings menu as a grid of icons](s5.jpg)

In **Setup** the first entry is **DVB Channels**: all channels, satellites, providers and the channels of the last scan, to look through
once without changing your bouquet.

## Screens you use every day

![The channels as cards over the live picture, with the genres above](s1.jpg)

**Channel list as cards.** The channels are a row of cards over the live picture, with the programme that is on now, its progress and what
is next. Above them are the genres of the bouquet that you can filter by, and the title and description of the selected programme. The list
remembers the genre and the channel of every bouquet. The red, green and yellow keys open the long lists of all channels, satellites and
providers in a window of their own, with the details of the selected channel. This is a setting: you can keep the classic list instead.

![The list of all channels, with the details of the selected channel](s7.jpg)

![The classic channel list: logos, what is on now and a side panel](s2.jpg)

**Classic channel list.** Logos, the programme that is on now with a progress bar, and a side panel with a preview picture, the description
and the next programmes. Four colour keys switch between all channels, satellites, providers and favourites.

![The grid EPG: a time line with a marker for now](s3.jpg)

**Grid EPG.** A time line with the channel logos at the left, a marker for the present time, and colour keys for TMDB search, adding a
timer, EPG search and AutoTimer.

![The infobar](s6.jpg)

**Infobar.** The logo, number and name of the channel, the programme on now with a progress bar and the time left, and the next programme.

## Pages

| Page | Content |
|---|---|
| [Use Cases](Use-Cases) | What you want to do and how you do it: watching TV, choosing a channel, programmes and recordings, setting up |
| [Menu map](Menu-Map) | A diagram of the menus and of the keys that lead to them, and where to find what |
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
