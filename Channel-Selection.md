# Channel selection

The skin has two channel selections: the **classic list**, which is the default, and the
**carousel**. In the carousel the channels are tiles in a row, and a row of **genres** above them
says which channels you see. This page is about the carousel.

![The channel selection: the genres above, the channels as tiles, what is on below](s6.jpg)

## Switching it on

1. Open **MENU** > **System** > **Material skin setup** (it is in the plugin browser as well).
2. Set **Channel selection** to **Carousel** and save.
3. Answer **Yes** to restart the GUI. The change applies after a restart.

The setting applies to the channel selection that **UP** / **DOWN**, **OK** and the list key open
while you watch TV. The radio channel list, picture in picture and the simple mode of enigma2 keep
their own lists. The carousel needs this skin: with another skin you get that skin's list.

To go back, set **Channel selection** to **Classic list** and restart. This also sets *Channel list
design* to the one-line design of the skin, if your image has that setting.

## What you see

From top to bottom:

- **The genres.** *All* and then the categories of the bouquet, for example *Action & Drama*,
  *Comedy* or *Kids*. The selected one is the light chip.
- **The channels.** Nine tiles in a row. The selected one is in the middle, light and a bit larger.
  A tile has the logo, the name of the channel, what is on now with a progress bar, and what is on
  next. The arrows at the left and the right say that the row goes on.
- **The selected channel.** The title, the time and the description of the programme that is on now.
- **The colour keys** at the bottom switch between all channels, satellites, providers and
  favourites, as in the normal channel list.

## Genres

The genres are the **markers** of the bouquet: the category names that a bouquet of the
Cockpit plugins (Rakuten TV, Samsung TV and others) has before the channels of the category.

- **All** shows every channel of the bouquet. The category names are tiles between the channels,
  as headings (*Action & Drama* in the picture). The cursor jumps over them, so it only stops on
  channels.
- **A genre** shows only the channels of that category. The headings are gone, the genre is the
  chip.
- A bouquet without markers has only *All*.

## Keys

| Key | What it does |
|---|---|
| **LEFT** / **RIGHT**, **UP** / **DOWN** | the previous / next channel (up and down are the same as left and right) |
| **PREVIOUS** / **NEXT** (also **BACK** / **FORWARD**) | the previous / next genre. After the last genre comes *All*, and before *All* the last genre |
| **OK** | tunes the selected channel |
| **CHANNEL UP** / **CHANNEL DOWN** | the next / previous bouquet |
| **EXIT** | closes the channel selection |

The channel list wraps around: to the left of the first channel is the last one.

## It remembers

The channel selection keeps the last **genre and channel of every bouquet**. When you open it
again, or come back to a bouquet, it has the genre that you left and the channel that was selected.
The channel that is playing is only the start, if the bouquet has not been used yet. If a channel
is not in the genre any more, the genre shows its first channel; if the genre is gone, it shows
*All*.

It is stored when the channel selection is closed and when you switch to another bouquet, in
`/etc/enigma2/MaterialSkinCockpit/lastselection.json`. Delete the file to start again.

## Status and limits

The carousel is a **prototype**. It is drawn by the skin from a list in Python
(`PyServiceList.py`), not by the list of enigma2.

- The description under the channels does not scroll: a long text is cut after about six lines.
- The next and previous channel of the infobar (channel up and down while watching) go through all
  channels of the bouquet, not only those of the genre.

## For developers

- The setting is `config.plugins.materialskincockpit.channel_selection` (`classic` or `carousel`),
  set in `MaterialSkinSetup.py`. `installCarousel` in `PyServiceList.py` gives the channel
  selection the screen `ChannelSelectionCarousel` and the Python list.
- `config.plugins.materialskincockpit.python_servicelist` (off by default, no setup entry) uses the
  Python list for the other service lists as well.
- The skin part is `screenpart_ChannelSelectionCarouselBody.yml` in `src/skin/default/`: the
  widgets `genrelist` and `list`, the chevrons and the event block. The tile is the `template` of
  the `list` widget, a Python dictionary like the one of the `TemplatedMultiContent` converter.
- `PyServiceList.py` has the list (`PyServiceList`), the genre list (`PyGenreBar`), the genre filter
  and the file of the last selection. Screens.ChannelSelection uses it through the same methods as
  the list of enigma2.
- The carousel itself is a feature of the listbox of this enigma2 (`carousel`, `carouselZoom`, ...),
  see `doc/LISTBOXES.md` there.
