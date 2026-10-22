# Pixmap colours

The PNG and SVG artwork follows the same Material roles as the screens. Nothing
is hand-edited: the artwork in `src/skin/default/` (433 PNG and 57 SVG) is generated
from the original artwork by `tools/recolor_pixmaps.py`, which reads the role
values from `colors.ymlinc`. Change a role value, rerun the tool, and the
artwork follows.

## How a pixel is recoloured

Each file has one of six treatments. The first matching rule in the tool's
`RULES` table wins.

| Treatment | For | Neutral (grey) pixels | Coloured pixels |
|---|---|---|---|
| `icon` | status icons, most of `icons/`, `dvr/`, `infobar/` | tone ramp | role for the hue, shading kept |
| `neutral` | menu icons, `screen_icons/`, audio/video logos, `window/`, `border/` | tone ramp | left as drawn |
| `plate` | keycaps in `buttons/` | plate ramp | none |
| `tile` | the thin EPG entry backgrounds in `epg/` | tone ramp | container role for the hue |
| `key` | `key_red/green/yellow/blue` | n/a | flat `md_key_*` colour |
| skip | see below | n/a | n/a |

**Tone ramp.** The artwork was drawn light-on-dark. Black becomes `md_surface`
and white becomes `md_on_surface`, with greys in between. This keeps the
original direction (light glyphs on a dark surface).

**Plate ramp.** Keycaps are a light plate with a dark glyph. Black (the glyph)
becomes `md_on_surface` and white (the plate) becomes
`md_surface_container_highest`. That makes the keys dark chips with light
labels.

**Hue to role.** A pixel counts as coloured when its saturation is 0.15 or more.
Its hue picks the role:

| Hue | Accent role | Container role |
|---|---|---|
| red | `md_error` | `md_error_container` |
| orange, yellow | `md_warning` | `md_warning_container` |
| green | `md_success` | `md_success_container` |
| blue | `md_primary` | `md_primary_container` |
| purple, magenta | `md_tertiary` | `md_secondary_container` |

`icon` pixels take the accent role, darkened by the pixel's brightness so
gradients and outlines survive. `tile` pixels stay close to the container role,
because they are backgrounds. The result is blended with the neutral value in
proportion to saturation, so pale highlights stay pale.

**SVG.** Hex colours and `white`/`black` in `fill`, `stroke` and `stop-color`
go through the same ramps.

## Left unchanged

100 files are skipped because they are full-colour artwork that
reads on the dark surface, or are not part of the on-screen theme:

- `weather_icons/` (weather illustrations)
- `ratings/` (age-rating badges, whose colours carry meaning)
- `iconsVFD/` (front-panel display icons)
- logos, the preview image, the default picon and the `.jpg`
- the red-to-green signal bar in `infobar/`

Coloured pixels in `neutral` files (for example the Jellyfin and Emby menu
logos) are also kept, so brand logos are not repainted.

## Regenerating

Needs Python 3 and Pillow. Source artwork is always read from git revision
`27a7196` (the last commit before any pixmap was recoloured), so the result is
always derived from the originals and the tool can be rerun safely.

```
python tools/recolor_pixmaps.py --out src/skin/default
```

Add `--dry-run` to check without writing. Each run takes under a minute. If a
file needs different handling, add a rule above the generic ones in `RULES`.

## Known limits

- **Judged on contact sheets, not on a screen.** Every recoloured PNG
  directory was reviewed on a Material surface colour. They have not been seen
  on a receiver, at real size, or over video.
- **SVGs are checked by diff only.** No SVG renderer was available, so the 57
  SVG files were verified by reading the changed colour values, not by looking
  at them. They use the same ramps as the PNGs.
- **One role per hue.** Multi-coloured icons are flattened to the role colours.
  This works for status icons but loses any intentional palette.
- **Hard-coded asset colours.** Window corner and border PNGs are recoloured as
  neutral chrome, so their edge shade may not match `md_surface` exactly. Check
  the window frames after switching.
