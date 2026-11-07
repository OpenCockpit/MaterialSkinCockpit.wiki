# Choice boxes

The choice boxes of the skin, the windows in which you choose one of a few entries (for example
the questions with several answers), have a
**fixed size**: the small window of the skin, the same frame as the context menus and the
bouquet selection. They do not size themselves to their content any more.

| | |
|---|---|
| Window | 932 x 805, in the middle of the screen |
| Body | 880 x 627, with the title in the header of the window like every other window |
| List | whole rows of 45 px, up to 13 of them; more entries scroll |

The text of a box (the question above the list) takes the height that it needs under the
title, and the list gets the rows that are left. If an entry has a description, a strip of
85 px at the bottom of the body shows the description of the selected entry, and the list stops
above it. At least one row is always left.

A box with only two choices is therefore as big as one with fifteen, with the list at the top of
the window and empty space under it.

## Which screens

All four screens that were a choice box have the same layout:

| Screen | Used for |
|---|---|
| `ChoiceBox` | every choice box that does not ask for a skin of its own |
| `SortbyChoiceBox` | a choice box with its own skin name, with the eight sort icons at the right edge of the screen |
| `MovieoffChoiceBox` | the same, with the title *Sorting* |
| `RecordTimerQuestion` | the question about a record timer in the channel list and the EPG (add a timer, select an action for it) |

The boxes that show a message with a few lines, `MessageBox` and `MessageBoxSimple`, are not
choice boxes and still size themselves to their text.

## Where it is

| | |
|---|---|
| Body | `src/skin/default/screenpart_ChoiceBoxBody.ymlinc`: the text, the list and the description, and a small applet that places them in the body (it does not resize or move the window) |
| Frame | `screenpart_Window.ymlinc` of Common, at the size `window_small_width` x `window_small_height` (`frames.ymlinc` of Common) |
| `ChoiceBox` | a member of the `ScreenSmall` family in `skin.yml` |
| The other three | `screen_SortbyChoiceBox.ymlinc`, `screen_MovieoffChoiceBox.ymlinc`, `screen_RecordTimerQuestion.ymlinc`: the frame and the body, placed like the other small windows |

To make the boxes smaller or bigger, use another window size of Common for the frame and the
body (`window_medium_*`, `window_large_*`) or define a new one in `frames.ymlinc`: the body is
placed from the size of the window, and the applet works with whatever size the list was given.
