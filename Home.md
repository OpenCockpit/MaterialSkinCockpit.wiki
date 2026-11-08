# MaterialSkinCockpit

A Material Design 3 skin for Open Enigma2 receivers in a dark theme.

- It is based on the E2-DarkOS skin by DimitarCC.
- It was completely refactored with Claude Code to use [SkinForge](https://github.com/OpenCockpit/SkinForge)'s hierarchical model: shared screen parts that are included and placed by relative positioning, and colours, fonts and corner radii that are defined once.
- The main menu (which opens when you press MENU) allows to define shortcuts to bouquets, channels, menu functions, and plugins that are used in daily usage.

![Screenshot](s1.jpg)

![Screenshot](s2.jpg)

![Screenshot](s3.jpg)

## Pages

| Page | Content |
|---|---|
| [Colour concept](Colour-Concept) | The dark theme: principles, the palette of colour roles, contrast, rules for new screens, the parameters that still need hex values, and how to change the theme |
| [Cockpit menu](Cockpit-Menu) | The MENU key opens your cockpit as two grids: media above (TV bouquets and channels), menu and plugins below (menu entries, plugins, extensions); the whole menu and the editors are behind its MENU key: the keys, the two lists, the colour buttons, the cursor, the editors (cockpit, bouquets and channels, buttons), where it is stored, how to switch it off |
| [Grid menus](Grid-Menus) | The menus as a grid of icons: the setting *Menu style*, the tiles, the keys, the icons |
| [Choice boxes](Choice-Boxes) | The choice boxes as a window of a fixed size (the small window frame): the size, the layout of text, list and description, the screens, the files |

## Sources

The skin sources are SkinForge YAML: `skin.yml` includes the `*.ymlinc` files of `src/skin/default/`, which `ymlcompile` compiles to the `skin.xml` that Enigma2 loads. See the [SkinForge wiki](https://github.com/OpenCockpit/SkinForge/wiki) for the language and the tools.
