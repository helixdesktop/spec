# org.gnome.Shell.Screenshot — behavioral notes

Companion to `org.gnome.Shell.Screenshot.xml`.

## Bus name and object

- Bus name: `org.gnome.Shell` (served by the shell)
- Object: `/org/gnome/Shell/Screenshot`

## Who may call it

Capturing the screen silently is restricted. Only callers that own one of
these well-known names may use the interface; others get
`org.freedesktop.DBus.Error.AccessDenied`:

- `org.freedesktop.impl.portal.desktop.helix` (Helix's portal backend,
  which asks the user or checks the app's permission first)
- `org.gnome.Screenshot` (the GNOME Screenshot app)

and that is not in an app sandbox (Flatpak, snap, or any process with a
root directory of its own): a sandboxed app could ship under one of
these IDs.

*GNOME does not document this; Helix's choice:* GNOME restricts this
interface too, but which callers it allows is not part of the contract;
the list above is Helix's.

## File names

`filename` (in `Screenshot`, `ScreenshotWindow` and `ScreenshotArea`) is
either an absolute path or a base name. A base name is saved in
`$XDG_PICTURES_DIR`, or in the home directory if that directory does not
exist. The image is always PNG; Helix adds `.png` when the name has no
extension of that kind, and never overwrites a file: if the name is taken,
it adds ` (2)`, ` (3)`, … before the extension. `filename_used` is the
absolute path written.

*GNOME does not document this; Helix's choice:* what happens when the name
is taken (the ` (2)` suffix above).

## Captures

All coordinates are logical (layout) pixels, the coordinate space of
`org.gnome.Mutter.DisplayConfig`. Images have as many pixels per logical
pixel as the highest scale among the monitors they cover; parts shown on a
monitor with a lower scale are scaled up. (*GNOME does not document
this; Helix's choice:* the highest scale.)

- `Screenshot(include_cursor, flash, filename)`: every monitor, one image
  covering the bounding box of the layout. Parts of the box no monitor
  shows are transparent.
- `ScreenshotWindow(include_frame, include_cursor, flash, filename)`: the
  focused window, cropped to its window geometry (client-side shadows are
  left out). With `include_frame` the title bar Helix draws for X11
  windows is included (see `contracts/wayland/README.md`, "Window
  frames"). Open popup menus show where they lie inside the window. Fails
  (`success` false) when no window has focus.
- `ScreenshotArea(x, y, width, height, flash, filename)`: that rectangle.
  `width` and `height` must be positive, otherwise the call fails with
  `org.freedesktop.DBus.Error.InvalidArgs`.

`include_cursor` draws the pointer into the image when it is inside the
captured part. `flash` briefly whitens the captured area on screen after
the capture. The calls return `success` false (and an empty
`filename_used`) when the capture or the file could not be written, and
while the session is locked.

## Interactive methods

These show the shell's own UI and return when the user is done. Only one
runs at a time; a second call while one is open fails with
`org.freedesktop.DBus.Error.Failed`. When the user cancels (Escape, or the
secondary button) the call fails with `org.freedesktop.DBus.Error.Failed`
and the message `Operation was cancelled`. (*GNOME does not document
this; Helix's choice:* the error for a cancelled call.)

- `SelectArea()`: the user drags out a rectangle on one monitor; returns
  it in logical layout coordinates.
- `PickColor()`: the user clicks a pixel; returns `{"color": (r, g, b)}`,
  sRGB values from 0 to 1.

**Cursor.** Over the area and point pickers the pointer is a crosshair
(`wp_cursor_shape_v1` shape `crosshair`), so a corner or pixel can be
aimed at precisely; the window picker keeps the arrow. When a picker
closes, the arrow comes back. (The capture overlay's cursors are below.)

**Keyboard.** *GNOME does not document this; Helix's choice:* the area
and point (and window) pickers work without a pointer. The first arrow
key makes the area (the middle quarter of the first monitor: half its
width and height, centered) or the point (the first monitor's middle);
the arrow keys then move it 10 logical px (with Shift 50, with Alt 1),
kept on its monitor; Ctrl with the arrows resizes the area, moving its
right and bottom edges (Right and Down grow it, Left and Up shrink it,
at least 10 px a side). Enter or Space picks the area or point; Escape
cancels. The area is shown as a dragged one (undimmed, outlined, its
size in a pill), the point as a small outlined box. The hints say so:
"Drag, or arrows to move and Ctrl+arrows to resize · Enter to confirm ·
Esc to cancel", "Click, or arrows and Enter, to pick a color · Esc to
cancel", "Click a window, or arrows and Enter, to capture it · Esc to
cancel". On the accessibility bus the hint is announced when the picker
opens and the keys' choice as it changes
(`contracts/dbus/org.a11y.atspi.md`, "Picking an area or a point").
- `InteractiveScreenshot()`: shows the capture overlay (below) and returns
  `(true, uri)` with the `file://` URI of the saved image, or
  `(false, "")` when the user cancels.
- `FlashArea(x, y, width, height)`: flashes the rectangle; `width` and
  `height` must be positive.

## Capture overlay (Helix)

Helix's screenshot UI, along the lines of Hyprshot (helixdesktop/apps#217).
Shown by `InteractiveScreenshot`, by the `show-screenshot-ui` and
`show-screen-recording-ui` keys (`contracts/gsettings/shell-keys.md`), by
the quick settings' Take Screenshot button and by the Screenshot app
(`org.helixdesktop.Screenshot` `Capture` with `mode` `overlay`, which the
app grid's Screenshot launches).

**Freeze.** Before it opens, every monitor is captured at once, and the
overlay shows that still picture: what the user picks is taken from it, so
menus, tooltips and video are taken as they looked when the key was
pressed. (A screen that cannot be captured is shown live instead, dimmed.)
*Helix's choice:* GNOME's UI also freezes; the freeze is cropped (window
included, as shown).

It covers every monitor. The current mode picks at once: in Region mode
(the start) a drag selects a region, so Print and a drag are one gesture.
A toolbar, a rounded panel 40 logical px above the bottom of the first
monitor, holds from the left round-cornered icon toggles in groups
(Helix's own symbols: a selection's corners, a window, a monitor; a
camera, a video camera; an arrow, a stopwatch), the toggle that is on in
the accent fill, then a large round capture button (a white disc in a
ring; red while Record is chosen) and a round close button. Under the
pointer a button is lit (Hovered; pressed: Pressed) and a tooltip above
the toolbar names it and its key ("Region (R)", "Capture (Enter)", "Close
(Esc)"); its key is also its description on the accessibility bus. A
click acts on release over the button (`components/README.md`, "Hover
and press"). The buttons:

- three modes, one chosen (R or S, W, C):
  - **Region** (the start): dragging with the primary button selects a
    rectangle on one monitor, which is shown undimmed with the rest
    dimmed, outlined in the accent with eight round white handles (its
    corners and the middles of its edges) and its size in pixels (the
    image's, "1280 × 720") in a small pill under it (above it at the
    monitor's bottom). Dragging a handle moves those sides (past the
    opposite side the rectangle flips); dragging inside it moves it,
    kept on its monitor; dragging elsewhere selects a new one. Capture
    (Enter) takes it;
  - **Window**: the window under the pointer (topmost of the active
    workspace's windows) is shown undimmed and outlined; clicking one
    takes it at once;
  - **Screen**: the monitor under the pointer is outlined in the accent,
    the others dimmed; clicking one takes it at once;

  in Region mode the arrow keys make, move and (with Ctrl) resize the
  rectangle as in the area picker (above); in Window mode they move a
  point as in the point picker, and the window under it is chosen; in
  Screen mode Right and Down choose the next monitor, Left and Up the one
  before. Capture takes the keyboard's choice;
- **Screenshot** / **Record** (V switches): what Capture does. Record is
  offered only from the keys, not to `InteractiveScreenshot` or the app;
  Window cannot be recorded (choosing Record leaves Window for Region),
  and neither can a timer be set;
- **Show Pointer** (P): whether the pointer is in the image or recording
  (off at the start); from the freeze, the pointer where it was when the
  overlay opened;
- **Timer** (T): a menu above the button of "No Timer", "3 Seconds", "5
  Seconds" and "10 Seconds", the chosen one checked; its button shows the
  seconds when one is set ("Timer: 3 Seconds" on the accessibility bus).
  With a timer, Capture closes the overlay and counts down (the countdown
  of `org.helixdesktop.Screenshot.md`, "Delay"), then captures the chosen
  region, window rectangle or monitor as it is then (the freeze happens
  when the countdown ends). The menu takes Up, Down, Home, End, Enter or
  Space; Escape, Tab or T closes it; a click elsewhere closes it;
- **Annotate Before Saving** (A), a toggle (off at the start), offered
  only while Helix's annotator is installed (the desktop file
  `org.helixdesktop.Screenshot.Annotator.desktop`, helixdesktop/apps#218)
  and the screenshot is to be saved; not with Record. With it on,
  Capture saves the screenshot as usual and opens it in the annotator
  (launched through that desktop file) instead of copying and
  announcing it: the annotator's Save writes the annotated image over
  that file, and its Copy copies it;
- **Capture** (or **Start Recording**), also Enter or Space: takes the
  screenshot of the selection, or starts recording it
  (`contracts/dbus/org.gnome.Shell.Screencast.md`). It does nothing in
  Region mode before a rectangle is selected, or in Window mode before a
  window is under the pointer or chosen;
- **Close**: cancels, as Escape.

**Keyboard only.** Tab and Shift+Tab move a focus ring along the
toolbar's buttons (from Region to Close); Enter or Space acts on the
focused one (without one, Enter is Capture). Every button also has its
key, above. On the accessibility bus the toolbar is a `Screenshot` tool
bar (`contracts/dbus/org.a11y.atspi.md`), and its hint, "R, W, C: region,
window, screen · V: record · P: pointer · T: timer · Enter: capture ·
Esc: cancel" ("… · T: timer · A: annotate · Enter: capture · Esc:
cancel" when Annotate Before Saving is offered), is announced when it
opens.

The pointer is a crosshair wherever a drag selects a new rectangle (in
Region mode, and while one is being dragged out, even over the toolbar);
over the selection's handles it is the matching resize cursor
(`nw-resize`, `n-resize`, … `w-resize`), inside the selection `move`
(also kept while one is dragged); over the toolbar, and in Window and
Screen modes, the arrow.

Escape or the secondary button cancels. The overlay is not part of the
capture. Images are saved as `Screenshot From YYYY-MM-DD HH-MM-SS.png`
(local time) in a `Screenshots` folder inside the pictures directory (as
for base names above), which is created if needed.

## Picking a window (Helix)

Helix-private, for its Screenshot portal backend: interface
`org.helixdesktop.ScreenshotWindowPicker` at the same object, with the same
callers allowed. `PickWindow(include_cursor, flash, filename)` dims every
monitor with the hint "Click a window, or arrows and Enter, to capture
it · Esc to cancel" (the keys as for `PickColor`, above).
Clicking a window captures it as `ScreenshotWindow` with `include_frame`
true does, and returns `(success, filename_used)`; clicking where there is
no window shows the hint again. Escape or the secondary button cancels:
the call fails with `org.freedesktop.DBus.Error.Failed` and the message
"Operation was cancelled" (as `SelectArea`).

## After a screenshot the user took (Helix)

For screenshots taken in the capture overlay, with the screenshot keys or
through `org.helixdesktop.Screenshot` (not for the other methods here,
which apps call), unless the caller asked otherwise (or the overlay's
Annotate Before Saving was on: the image is then saved and opened in the
annotator, above, and neither copied nor announced):

- The image is saved, and put on the clipboard as `image/png`,
  replacing what was there, so it can be pasted at once (X11 apps
  included). *Helix's choice (Hyprshot's):* always both.
- A notification says "Screenshot captured" with the body "You can paste
  the image from the clipboard." ("Saved as NAME." when it was not
  copied). Its icon and, under the text, a preview (fitted in the
  banner's width, 140 logical px high) show the image. Clicking it
  (Open) opens the image with the default application for PNG images.
  Its buttons:
  - **Show in Files** shows the image in the file manager
    (`org.freedesktop.FileManager1` `ShowItems`), or opens the
    `Screenshots` folder when there is no file manager service;
  - **Copy** puts the image on the clipboard again;
  - **Delete** moves the file to the trash (deletes it where there is no
    trash);
  - **Edit with APP**, when `org.helixdesktop.shell`
    `screenshot-edit-command` is set
    (`contracts/gsettings/org.helixdesktop.shell.md`): runs that command
    with the file. APP is the name of the installed app whose
    executable the command runs, else the program's file name;
  - **Annotate**, while Helix's annotator is installed (the desktop
    file `org.helixdesktop.Screenshot.Annotator.desktop`,
    helixdesktop/apps#218): opens the file in the annotator, launched
    through that desktop file (`helix-screenshot --annotate FILE`).

  A screenshot only copied (not saved) is announced without buttons or
  preview.
