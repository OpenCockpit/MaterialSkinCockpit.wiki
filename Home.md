# MaterialSkinCockpit

A Material Design 3 skin for Open Enigma2 receivers in a dark theme.

- It is based on the E2-DarkOS skin by DimitarCC.
- It was completely refactored with Claude Code to use [SkinForge](https://github.com/OpenCockpit/SkinForge)'s hierarchical model: shared screen parts that are included and placed by relative positioning, and colours, fonts and corner radii that are defined once.
- The skin only supports OpenViX.

![Screenshot](s1.jpg)

![Screenshot](s2.jpg)

![Screenshot](s3.jpg)

## Pages

| Page | Content |
|---|---|
| [Colour concept](Colour-Concept) | The dark theme: principles, the palette of colour roles, contrast, rules for new screens, the parameters that still need hex values, and how to change the theme |
| [Favorites menu](Favorites-Menu) | The MENU key opens your favorites (menu entries, plugins, extensions) and a tile for the whole menu: the keys, the editor, where they are stored, how to switch it off |

## Sources

The skin sources are SkinForge YAML: `skin.yml` includes the `*.ymlinc` files of `src/skin/default/`, which `ymlcompile` compiles to the `skin.xml` that Enigma2 loads. See the [SkinForge wiki](https://github.com/OpenCockpit/SkinForge/wiki) for the language and the tools.
