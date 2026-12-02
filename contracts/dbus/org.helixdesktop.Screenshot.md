# org.helixdesktop.Screenshot — behavioral notes (Helix)

Companion to `org.helixdesktop.Screenshot.xml`. Helix-private: the
Screenshot app (`helix-screenshot`, helixdesktop/apps#217) takes its
screenshots through it, the way Hyprshot takes them: press a key, pick
with the mouse (or not at all), and the image is saved, copied and
announced. The shell's own keys and its capture overlay
(`org.gnome.Shell.Screenshot.md`, "Capture overlay") run the same flows.

## Bus name, object and callers

- Bus name: `org.gnome.Shell` (served by the shell)
- Object: `/org/gnome/Shell/Screenshot`
- Callers: as for `org.gnome.Shell.Screenshot` (the caller owns
  `org.gnome.Screenshot` or the portal backend's name and is not in an app
  sandbox); others get `org.freedesktop.DBus.Error.AccessDenied`.
- `Version` (property, `u`): 1.

A shell without this interface (GNOME Shell, an older Helix) answers
`org.freedesktop.DBus.Error.UnknownMethod`, `UnknownInterface` or
`UnknownObject`; the app then says so (and falls back to
`org.gnome.Shell.Screenshot` where it can).

## Capture(options) → result

Takes one screenshot and returns when it is done or cancelled. Only one
pick runs at a time: a second call while one is open fails with
`org.freedesktop.DBus.Error.Failed` ("another selection is in
progress").

### Options

Unknown keys are ignored; a known key of the wrong type, or a bad value,
fails with `org.freedesktop.DBus.Error.InvalidArgs`.

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `mode` | `s` | `overlay` | `overlay` (the capture overlay with its toolbar), `region`, `window` or `output` (one of them at once, no toolbar), or `screen` (every monitor at once, as `Screenshot`; no picking) |
| `active` | `b` | false | with `window` or `output`: no picking; the focused window, or the monitor under the pointer |
| `freeze` | `b` | true | pick over a picture of the screen taken first (below) |
| `pointer` | `b` | false | draw the pointer into the image |
| `frame` | `b` | true | the focused window with the title bar Helix draws for X11 windows (`active` window only) |
| `delay` | `u` | 0 | seconds to count down first (at most 99) |
| `save` | `b` | true | save a file |
| `path` | `s` | | where to save (absolute; `.png` is not added); empty or absent: `Screenshot From YYYY-MM-DD HH-MM-SS.png` in the `Screenshots` folder of the pictures directory |
| `overwrite` | `b` | false | replace a file at `path`; otherwise a taken name gets ` (2)`, ` (3)`, … |
| `copy` | `b` | true | put the image on the clipboard as `image/png` |
| `notify` | `b` | true | announce it (below) |
| `notify-timeout` | `i` | -1 | the banner's time on screen in ms (-1 the default, 0 until dismissed) |
| `flash` | `b` | true | whiten the captured area briefly |
| `raw-fd` | `h` | | also write the PNG image into this file descriptor |

`active` with a mode other than `window` or `output` is invalid, as is
a relative `path`.

### What happens

1. **Every monitor** (`screen`): after the countdown (if `delay`), the
   whole layout is captured, as `Screenshot` does. No picker opens.
   **Active** (`active`): after the countdown (if `delay`), the focused
   window (as `ScreenshotWindow`) or the monitor the pointer is on (as
   `ScreenshotArea` of that monitor) is captured. No picker opens.
2. **Picking** (`region`, `window`, `output`, `overlay`): for a mode
   other than `overlay` the countdown comes first. Then, with `freeze`,
   every monitor is captured at once (the freeze) and the picker opens
   over that still picture, so menus, tooltips and video are taken as
   they were; what changes on screen while the user picks is not in the
   image. Without `freeze` the picker is see-through (dimmed) and the
   capture is taken when the pick ends, of what is shown then.
   - `region`: drag out a rectangle; it is taken when the drag ends.
   - `window`: the window under the pointer (topmost of the active
     workspace's windows) is shown undimmed and outlined; a click takes
     it. From the freeze it is the window's rectangle as it was shown
     (what overlapped it included); without `freeze` it is the window
     alone (as `ScreenshotWindow` takes it).
   - `output`: the monitor under the pointer is outlined in the accent,
     the others dimmed; a click takes all of it.
   - `overlay`: the capture overlay (`org.gnome.Shell.Screenshot.md`),
     with Show Pointer as `pointer` and its timer set to `delay` (rounded
     up to one of its choices, at most 10 s); its timer counts down
     after the pick. It offers Annotate Before Saving only with `save`
     (and the annotator installed); chosen, the image is saved and
     opened in the annotator, and not copied or announced (step 3).
   The hint at the top of the first monitor says how, and the keys work
   as in the area and window pickers: arrows and Enter pick a region or a
   point on a window; for `output`, Right and Down choose the next
   monitor, Left and Up the one before, Enter takes it.
3. The image is flashed, written to `raw-fd`, saved, copied and announced
   as the options say.

**Cancelling.** Escape or the secondary button (or the overlay's Close)
cancels: the call fails with `org.freedesktop.DBus.Error.Failed` and the
message `Operation was cancelled`. Nothing is saved, the clipboard keeps
what it had and nothing is announced.

**Delay.** A small disc counting the seconds down (a 96 logical px
circle in the middle of every monitor) is shown during the delay. It
takes no input (clicks go through it) and never the keyboard (so a menu
the user opens meanwhile stays open), and it is gone before the screen
is captured: it is never in the image. *Helix's choice:* a picking mode
counts down before the freeze, so the user can open a menu or hover
over something first and pick over it afterwards; the overlay's timer
counts down after the pick (below).

**Errors.** `org.freedesktop.DBus.Error.Failed` with a message: "the
session is locked", "no window is focused" (active window with none
focused), "the screenshot could not be taken (…)", or the reason a file
could not be written ("Cannot save …: …").

### Result

| Key | Type | Meaning |
|-----|------|---------|
| `path` | `s` | the file saved (absent when `save` was false) |
| `area` | `(iiii)` | the layout rectangle captured (x, y, width, height, logical px) |

Images have as many pixels per logical pixel as the highest scale among
the monitors they cover, as for `org.gnome.Shell.Screenshot`.

## Announcing

A screenshot saved or copied is announced with the notification
described in `org.gnome.Shell.Screenshot.md`, "After a screenshot the
user took".
