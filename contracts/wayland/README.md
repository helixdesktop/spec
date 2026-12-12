# Wayland contracts (GNOME 51)

Notes on protocols and usage expected for a GNOME-compatible session under Helix.

## Core expectations

- Standard Wayland protocols sufficient for normal desktop operation (xdg-shell, primary selection, etc.). As mutter, Helix does not offer `xdg-decoration` (see "Window frames").
- `wlr-layer-shell-unstable-v1` (or equivalent) for shell surfaces (panels, notifications, OSD).
- Mutter/GNOME-specific private protocols are out of scope for initial compatibility; public portals and D-Bus are preferred. The exception is the part of `gtk_shell1` GTK 3 needs (see "GTK shell" below).

## More Wayland protocols (Helix)

**Idle inhibition** (`zwp_idle_inhibit_manager_v1`). While a surface with
an inhibitor is shown (its window mapped on the active workspace and not
minimized, or a shown shell surface), the session counts as in use: the
`IdleMonitor` idle time stays at 0, so the screen neither blanks nor locks.

**Pointer constraints** (`zwp_pointer_constraints_v1`) and **relative
pointer** (`zwp_relative_pointer_manager_v1`). A lock or confinement takes
effect while its surface has pointer focus (oneshot ones end when it
loses focus; persistent ones come back with focus). While locked the
pointer stays put and only relative motion is reported; when the lock
ends the pointer moves to the surface's cursor position hint, if it set
one. While confined the pointer stays inside the confinement region.
Relative motion carries the device's unaccelerated deltas (nested: the
host's motion).

**Shortcut inhibition** (`zwp_keyboard_shortcuts_inhibit_manager_v1`).
When a surface asks, the shell asks "Allow APP to use all keyboard
shortcuts?" with **Deny** / **Allow**, naming the app (as the share dialog
does). The answer is stored in the permission store
(`org.freedesktop.impl.portal.PermissionStore`, table `gnome`, id
`shortcuts-inhibitor`, the app id with `["GRANTED"]` or `["DENIED"]`) and
not asked again; apps without an app id are asked every time and nothing
is stored. While an allowed surface has keyboard focus, Helix's own
shortcuts and the shell's bindings go to the app, except
`org.gnome.mutter.wayland.keybindings restore-shortcuts` (default
`<Super>Escape`), which ends the inhibition until the surface gets
keyboard focus again, and switching virtual terminals.

*GNOME does not document this; Helix's choice:* the permission store
table and id (`gnome` / `shortcuts-inhibitor`), used so that GNOME Settings
can show and revoke the answers.

**Xwayland keyboard grabs** (`zwp_xwayland_keyboard_grab_manager_v1`,
Xwayland only). With `org.gnome.mutter.wayland xwayland-allow-grabs`
true, an X11 window may grab the keyboard when its `WM_CLASS` name or
class matches an entry of `xwayland-grab-access-rules` or of Helix's
built-in list, or when it asked for it, and no `!` entry of the rules
denies it (`*` and `?` wildcards; `!` entries win over everything). It
then gets all keys, as an allowed shortcut inhibitor does, until it ends
the grab or `restore-shortcuts` is pressed.

- The built-in list: `Xephyr`, `Xnest`, `VirtualBox Machine`,
  `VirtualBoxVM`, `Vncviewer`, `vncviewer`, `remote-viewer`, `xfreerdp`,
  `rdesktop`, `qemu*` (nested X servers, virtual machine and remote
  desktop viewers).
- Asking: an X11 client sends a `ClientMessage` of type
  `_XWAYLAND_MAY_GRAB_KEYBOARD` for its window to the root window
  (substructure masks), `data32[0]` 1 to ask and 0 to stop asking. The
  compositor's own Xwayland connection receives it; the answer lasts for
  that window id.
- *GNOME does not document this; Helix's choice:* mutter's built-in list
  (the schema only names a placeholder) and how it handles the
  `ClientMessage`; the list and handling above are Helix's.

**App and theme icons** the shell draws (dock, app grid, search
results, window switcher, notifications) are looked up as the icon theme
specification describes: the theme named by `org.gnome.desktop.interface
icon-theme`, then the themes it inherits from, then `hicolor`, the first
theme holding the icon at any size winning, and within it a scalable
image (SVG), else the smallest image at least as large as drawn, else
the largest. A directory's size is its `Size` times its `Scale`, and a
PNG is taken at its directory's size even where the theme calls the
directory scalable (elementary-xfce marks its fixed-size PNG directories
`Type=Scalable`). One departure (Helix's choice): when the winning theme only has images
smaller than drawn, the search goes on through the remaining themes for
a scalable image or one large enough, and uses the small one only if
none is found, so a theme with only small app icons (elementary-xfce
stops at 48 pixels for most apps) does not leave them blurred in the app
grid.

**Window icons** (`xdg_toplevel_icon_manager_v1`, version 1): see
"Window switching" for where they show. Helix announces the image sizes
it wants (`icon_size`, then `done`) when the manager is bound. An icon's
images are copied when `add_buffer` arrives (the protocol forbids
changing them afterwards), so a client may destroy the buffer at any
time and `no_buffer` is never raised; a buffer that is not wl_shm or not
square raises `invalid_buffer`, and `set_name` or `add_buffer` on an icon
already given to a toplevel raises `immutable`. A later image of the same
size and scale replaces the earlier one; images in formats other than
ARGB8888 and XRGB8888 are left out, as are (*Helix's choice:* to bound
what a client can make the compositor hold) images larger than 512
pixels a side, images past 8 in one icon, and images that would take a
client's icon pixels past 32 MiB. `set_icon` takes effect with the
toplevel's next commit; an icon with neither a name nor images, or none,
unsets it.

**Xwayland options** (`org.gnome.mutter.wayland`, read when Xwayland
starts, so changes take effect in the next session):
`xwayland-disable-extension` `Security` and `Xtest` disable the X
`SECURITY` and `XTEST` extensions, when this Xwayland can switch them off
(otherwise the flag is ignored); `xwayland-allow-byte-swapped-clients`
lets X11 clients of the other byte order connect (Xwayland refuses them
otherwise).

**X11 apps: scaling and settings.** Xwayland's coordinate space is
scaled by `org.gnome.mutter.wayland xwayland-scaling-factor`, rounded to a
whole number between 1 and 4; 0 (the default) means automatic, which in
Helix is the largest monitor scale rounded to a whole number (1.25 gives 1,
1.5 and 1.75 give 2). At scale *n* the X screen is *n* times the size of
the monitors' logical layout: X11 apps draw *n* times larger, and Helix
shows their windows *n* times smaller (Wayland apps are unaffected). The
scale follows the setting and monitor changes while the session runs;
X11 apps that cannot change scale while running look right after they are
restarted. Apps that do not scale themselves look smaller at a scale
above 1. Xwayland's own HiDPI mode is not used: the compositor does the
scaling.

Helix is the XSETTINGS manager of Xwayland's screen (it owns
`_XSETTINGS_S0`, announces itself with a `MANAGER` client message, and
keeps the `_XSETTINGS_SETTINGS` property of its window, per the
freedesktop XSETTINGS specification, little-endian, the serial raised on
each change). It publishes, from GSettings:

| Setting | Value |
|---------|-------|
| `Gdk/WindowScalingFactor` | the Xwayland scale |
| `Gdk/UnscaledDPI` | 96 × `text-scaling-factor` × 1024 |
| `Xft/DPI` | 96 × `text-scaling-factor` × scale × 1024 |
| `Xft/Antialias`, `Xft/Hinting` | 1 unless `font-antialiasing` / `font-hinting` is `none` |
| `Xft/HintStyle` | `hint` + `font-hinting` (`hintslight`, …) |
| `Xft/RGBA` | `font-rgba-order` when `font-antialiasing` is `rgba`, else `none` |
| `Net/ThemeName`, `Net/IconThemeName`, `Gtk/FontName`, `Gtk/KeyThemeName` | `gtk-theme`, `icon-theme`, `font-name`, `gtk-key-theme` |
| `Gtk/CursorThemeName`, `Gtk/CursorThemeSize` | `cursor-theme`, `cursor-size` × scale |
| `Net/CursorBlink`, `Net/CursorBlinkTime`, `Gtk/CursorBlinkTimeout` | `cursor-blink`, `cursor-blink-time`, `cursor-blink-timeout` |
| `Gtk/EnableAnimations`, `Gtk/OverlayScrolling` | `enable-animations`, `overlay-scrolling` |
| `Gtk/DecorationLayout` | `org.gnome.desktop.wm.preferences button-layout` |
| `Net/EnableEventSounds`, `Net/SoundThemeName` | `org.gnome.desktop.sound event-sounds`, `theme-name` |
| `Net/DoubleClickTime` | `org.gnome.desktop.peripherals.mouse double-click` |
| `Net/DndDragThreshold` | `org.gnome.desktop.peripherals.mouse drag-threshold` × scale |
| `Net/EnableInputFeedbackSounds` | `org.gnome.desktop.sound input-feedback-sounds` (1 or 0) |
| `Gtk/RecentFilesEnabled`, `Gtk/RecentFilesMaxAge` | `org.gnome.desktop.privacy remember-recent-files` (1 or 0), `recent-files-max-age` |

(keys without a schema are in `org.gnome.desktop.interface`;
`text-scaling-factor` is taken between 0.5 and 3). The root window's
`RESOURCE_MANAGER` gets `Xft.dpi` (96 × `text-scaling-factor` × scale),
`Xft.antialias`, `Xft.hinting`, `Xft.hintstyle`, `Xft.rgba`,
`Xcursor.theme` and `Xcursor.size` (`cursor-size` × scale), replacing
earlier lines of those names and keeping others. Both follow setting
changes. If another XSETTINGS manager already owns the selection, Helix
publishes nothing.

*GNOME does not document this; Helix's choice:* how the automatic
Xwayland scale is picked, and what is published over XSETTINGS and
`RESOURCE_MANAGER` (gnome-settings-daemon's full list, its DPI rules,
merging or replacing), as above.

**Xwayland's display.** Helix lets Smithay pick the first free display
from `:0` to `:32`; when all are taken it tries `:33` to `:99` in turn.

**X authorization.** As mutter does, Xwayland runs with `-auth` and a
random MIT-MAGIC-COOKIE-1 (16 bytes from the kernel), kept in
`$XDG_RUNTIME_DIR/xauth_helix-Xwayland.<compositor pid>` (mode 0600, two
entries: `FamilyLocal` with the host name and `FamilyWild`, both for the
display number). The name starts with `xauth_` because snapd's `x11`
interface lets confined snaps read only a few names there (`xauth_*`,
mutter's own and `.Xauthority`; helixdesktop/desktop#346). Only clients
with the cookie may connect. The session
gets `XAUTHORITY` (the file) through `Setenv`, before `DISPLAY`, and so
does the compositor's `--command`. Xwayland listens only on its socket in
`/tmp/.X11-unix` (*Helix's choice:* no abstract socket, which any process
sharing the network namespace could reach). Without a runtime directory
to keep the file in, Xwayland is not started.

**Foreign toplevels** (`zxdg_exporter_v2`/`zxdg_importer_v2`, and v1). An
app (typically a portal) may make its toplevel a dialog of another app's
exported toplevel: it is then placed and kept as dialogs are (see
"Window-management settings").

**GTK shell** (`gtk_shell1`, GNOME's own protocol, version 7). GTK 3 has
no other way to say a dialog is modal, so Helix offers it as mutter does:
`gtk_surface1.set_modal`/`unset_modal` make a window modal or not, as
`xdg_dialog_v1` does (until that `gtk_surface1` is destroyed);
`gtk_shell1.system_bell` rings the bell as `xdg_system_bell_v1` does;
`gtk_surface1.request_focus` with an activation token is an
`xdg_activation_v1` activation with it, and `present` (or
`request_focus` without a valid token) makes the window want attention
unless its app has the focused window (see "Windows wanting
attention"). `titlebar_gesture` (version 5: GTK then leaves double,
middle and right clicks on its own title bars to the compositor) does
what `action-double-click-titlebar`, `action-right-click-titlebar` and
`action-middle-click-titlebar` say, as a click on Helix's own title bars
does; unknown gestures are ignored.
Version 6 adds no requests (surface offsets, `wl_surface.offset`, are
Smithay's). `set_a11y_properties` (version 7) keeps the window's
accessibility bus name and toplevel object path for
`org.freedesktop.a11y.PointerLocator`
(`contracts/dbus/org.freedesktop.a11y.KeyboardMonitor.md`). No
capabilities are announced (no global app menu, menu bar or desktop
icons); app menu paths are ignored.

*GNOME does not document this; Helix's choice:* the version offered, and
the requests ignored.

**Gestures.** Some swipes are Helix's own and are not passed to apps.
A finished swipe does one of:

- **sideways** (at least 100 logical pixels, and more sideways than up
  or down): switch workspace the way the content was pulled (fingers
  moving left show the next workspace, to the right; moving right the
  previous one), as GNOME does regardless of `natural-scroll`; there is
  none past the first or last workspace;
- **up** (at least 100 logical pixels, more up than sideways): open the
  overview; when it is already open, show its application grid
  (`org.gnome.Shell` `OverviewActive`, `ShowApplications`);
- **down**: close the overview when it is open.

A cancelled swipe, or one while the session is locked, does nothing.

*GNOME does not document this; Helix's choice:* the finger counts,
distances, edges and what each swipe does, as here.

- **Touchpads** (`zwp_pointer_gestures_v1`, bare hardware): swipes with 3
  or 4 fingers are Helix's, measured by libinput's swipe motion. Other
  gestures (two-finger swipes, pinches, holds) go to the surface under
  the pointer.
- **Touchscreens** (and remote desktop virtual touchscreens): when a
  third finger touches while two are down, the touch points become
  Helix's (apps get `wl_touch.cancel`; further touches go to Helix until
  every finger has lifted); the swipe is the average movement of the
  fingers from where each went down to where it lifted.
- **Edge swipes** (touchscreens): a single finger that goes down within
  16 logical pixels of an edge of the monitor it touches (the nearest
  edge in a corner) and moves at least 48 logical pixels inwards, more
  inwards than along the edge, becomes Helix's (apps get
  `wl_touch.cancel`); when it lifts: from the bottom edge, **up**; from
  the top edge, **down**; from the left edge, the previous workspace;
  from the right edge, the next. A second finger before that leaves the
  touch to the app.
- Not yet tested with a real touchscreen or touchpad: the recognizer is
  checked by unit tests, and touchscreen swipes in a nested session with
  a remote desktop virtual touchscreen (helixdesktop/desktop#56).

**Frame timing.** `wp_presentation` feedback reports when a frame was
shown (the monitor's vblank, its refresh interval and sequence) or that
it was discarded. `wp_fifo_manager_v1`: a commit waiting on a FIFO barrier
is applied after the next frame of the surface's monitor.
`wp_commit_timing_manager_v1`: a commit with a target time is applied at
the first frame at or after it. Commits of windows not shown (minimized,
on another workspace) are not held back. `wp_single_pixel_buffer_manager_v1`
is offered.

**Drawing only what changed.** On bare hardware and nested, a monitor is
drawn only when something on it changed since the buffer being drawn was
last shown; when nothing did, Helix looks again about one refresh later
(frame callbacks still go out), so an idle desktop costs next to nothing.

**Explicit sync** (`wp_linux_drm_syncobj_manager_v1`). Offered when the
GPU Helix renders with can wait on DRM syncobj timeline points with an
eventfd (bare hardware: the GPU it drives; nested: the host GPU's render
node). A commit with an acquire point is applied once that point is
signalled; the release point is signalled once Helix no longer uses the
buffer. GPU buffers committed without explicit sync wait for their
implicit (dmabuf) fences before the commit is applied, with or without
this protocol.

## Pointer image (Helix)

The pointer shows what the app under it asks for: its own image
(`wl_pointer.set_cursor` with a surface, drawn with the hotspot it gave at
the monitor's scale; it gets frame callbacks while shown), a named cursor
(`wp_cursor_shape_manager_v1`, version 2: all its shapes; for the pointer
taken while one of the app's surfaces has the pointer, or started the
pointer grab, the request's serial not compared; for tablet tools see
`contracts/gsettings/input-settings.md`; an unknown shape is the
protocol's `invalid_shape` error), or nothing. Elsewhere (desktop, panels
that set none, Helix's title bars and window edges) it is the theme's
default or resize cursor (on the desktop, `progress` while an app the
shell launched is starting: "Launch feedback"). Helix's shell names a cursor on every one of
its surfaces as the pointer enters it, so another app's cursor never
stays over the panel, dock or desktop: the arrow, or the screenshot
pickers' crosshair and resize cursors
(`contracts/dbus/org.gnome.Shell.Screenshot.md`).

Named cursors come from the XCursor theme
`org.gnome.desktop.interface cursor-theme`, at `cursor-size` logical
pixels (the theme's nearest size for the monitor's scale, rounded up to a
whole number); a name the theme lacks falls back to its older X name, then
to `default`; with no usable theme Helix draws a plain arrow. Animated
cursors animate. Changes to either key apply at once.

Nested, the host window shows named cursors itself (from the host's
theme); an app's own image is drawn by Helix, with the host's pointer
hidden over the window meanwhile.

Screenshots that include the pointer, and screen casts with the cursor
embedded or as metadata, show the same image Helix draws. Nested,
screenshots and embedded cursors show only an app's own image (the host
draws named cursors), while cursor metadata carries the theme's image for
named cursors.

## Color management (Helix)

Helix offers `wp_color_manager_v1` (version 1). It composites in its own
space: BT.709 (sRGB) primaries, gamma 2.2 encoding, reference white at
the full signal; surfaces without an image description are taken to be
in it. Surfaces whose image description says otherwise are converted
into it as they are drawn; in the BT.2100 color mode the whole result
is then converted for the monitor ("Color modes" in
`org.gnome.Mutter.DisplayConfig.md`).

- Advertised: the perceptual and relative render intents (drawn the
  same); the features `icc_v2_v4`, `parametric`, `set_primaries`,
  `set_tf_power`, `set_luminances`, `set_mastering_display_primaries`,
  `extended_target_volume` and `windows_scrgb`; the transfer functions
  `bt1886`, `gamma22`, `gamma28`, `ext_linear`, `log_100`, `log_316`,
  `srgb`, `ext_srgb`, `st2084_pq` and `hlg`; the primaries `srgb`,
  `pal_m`, `pal`, `ntsc`, `generic_film`, `bt2020`, `dci_p3`,
  `display_p3` and `adobe_rgb`. `st240`, `xvycc` and `st428` are not
  offered (helixdesktop/desktop#80); other named values are the creator's `invalid_tf` /
  `invalid_primaries_named` errors. Target volumes beyond the primary
  volume are taken: the conversion is the same matrix, values outside
  0–1 are converted, not clipped, and only the composition clips (below
  0, and above reference white on SDR monitors).
- **ICC profiles** (`create_icc_creator`): `set_icc_file` takes 1 byte
  to 32 MB (`bad_size`) of a regular file (`bad_fd`) within it
  (`out_of_file`), once (`already_set`); the file is kept and the
  profile read by `create`, then let go. A client may have at most 8
  such files waiting for `create`; past that, the description made fails
  (`operating_system`). `create` without it is `incomplete_set`. Matrix/curve RGB profiles
  (v2 and v4) are taken: the `rXYZ`, `gXYZ` and `bXYZ` colorants (D50,
  as ICC keeps them) as primaries with a D50 white (so they are adapted
  to D65 like other primaries), and the `rTRC`, `gTRC` and `bTRC` curves
  (each, the red one standing in for a missing one): a parametric curve
  (types 0–4) exactly, an identity or gamma curve exactly, a sampled
  curve as the power giving its value at mid-gray. LUT-based profiles
  (an `A2B0`, else `A2B1`, of type `mft1`, `mft2` or `mAB `, 3 in and 3
  out, XYZ or Lab connection space) are evaluated: the primaries are the
  chromaticities of full red, green and blue, the white that of full
  white, and each channel's curve the power giving the luminance of its
  half value relative to its full value; their colour lookup table is
  not applied pixel by pixel, so profiles far from a matrix/curve model
  are approximated. Luminances are SDR's defaults. A profile that is not
  RGB, or has neither colorants nor such a table, or a curve or table
  Helix cannot read, gives a description that fails with `unsupported`; a
  read error, `operating_system`. Such descriptions give no information.
- Parametric descriptions follow the protocol: the transfer function and
  primaries are required (`incomplete_set`), each property is set once
  (`already_set`), `set_tf_power` takes exponents from 1.0 to 10.0,
  luminances must lie above the minimum, and `max_cll` / `max_fall` must
  fit each other and the mastering luminance range
  (`invalid_luminance`). Unset luminances take the transfer function's
  defaults (`st2084_pq`: 0.005 / 10000 / 203 cd/m²; `hlg`: 0.005 /
  1000 / 203; others 0.2 / 80 / 80); with `st2084_pq` the maximum is the minimum plus 10000 cd/m². A
  created description is ready at once; equal descriptions share an
  identity (among the first 256 different ones; each later different
  one gets an identity of its own). Descriptions from creators and `create_windows_scrgb` give
  no information (`no_information`); those of monitors and surface
  feedback do: primaries (and their name when named), transfer function,
  luminances, target primaries and luminance (the description's own
  when no mastering values were set), and `max_cll` / `max_fall` when
  set.
- Windows-scRGB is `srgb` primaries with `ext_linear`; Helix takes 1.0
  (80 cd/m²) as reference white, as EGL's scRGB-linear color space does
  (the protocol leaves the reference unknown).
- A surface's description (`set_image_description`, any ready one with a
  render intent offered; `unset_image_description`; destroying the
  object unsets it) takes effect on its next commit. A second
  `wp_color_management_surface_v1` for a surface is `surface_exists`;
  once the surface is gone the object is inert (`inert`).
- **Conversion.** A window drawn with a surface whose description is not
  already the composition space (BT.709 primaries with the `srgb`,
  `ext_srgb` or `gamma22` transfer function and reference white at the
  maximum) is drawn from its surfaces' textures, those surfaces through a
  shader: the transfer function is decoded (`st2084_pq` to cd/m², `bt1886`
  as a 2.4 power, `ext_linear` as is, `srgb` piecewise, a power as given;
  negative values keep their sign; `log_100` and `log_316` as 10 to the
  power of 2 (2.5) × (value − 1), 0 at 0; ICC curves as above; `hlg`
  through its inverse OETF to
  scene light, then its OOTF: each channel times the luminance Ys —
  from the description's primaries — to the power γ − 1, with γ = 1.2 +
  0.42 log10(max luminance / 1000), and times the max luminance),
  scaled so the description's reference white is 1.0, converted to
  BT.709 (Bradford adaptation when the white points differ), with
  negative values made 0, and encoded with gamma 2.2. Values above 1.0
  (brighter than reference white) are kept: a BT.2100 monitor's
  half-float frame holds them and its pass tone maps them
  (`org.gnome.Mutter.DisplayConfig.md`, "Color modes"); an SDR
  monitor's 8-bit frame clips them. Such windows fade but do not grow or shrink
  as they open and close, and are drawn again in full each frame. Shell
  surfaces (layer surfaces) are not converted.
- Monitors: in color mode 0 a monitor's description is sRGB (`srgb`
  primaries — red 0.64/0.33, green 0.30/0.60, blue 0.15/0.06, white
  0.3127/0.3290 — the `srgb` transfer function, luminances 0.2 / 80 / 80
  cd/m²). In the BT.2100 color mode it is `bt2020` primaries (red
  0.708/0.292, green 0.170/0.797, blue 0.131/0.046, white
  0.3127/0.3290), `st2084_pq`, and as luminances its minimum and maximum
  (from its EDID, else 0.005 and 1000 cd/m²) and the reference white,
  with the same target luminance. When a monitor's color mode changes,
  its `wp_color_management_output_v1` objects get
  `image_description_changed`. A monitor that has gone away gives a
  description that fails with `no_output`.
- Every surface's preferred description is sRGB (as above), since that
  is the composition space; `preferred_changed` is sent only if a
  surface's preferred description changes (it does not).

## GPU buffers (Helix)

Helix offers `zwp_linux_dmabuf_v1` so apps can hand it GPU buffers instead
of copying pixels through shared memory. Its default feedback (version 4
and later) names the GPU Helix renders with (its DRM render node) as the
main device, with the formats and modifiers that GPU can import, so
Mesa's and other EGL implementations find the right GPU without
`wl_drm`. When nested, that is the GPU of the host window's EGL display,
if it can be found; otherwise only the version 3 format list is offered.

## GNOME 51 notes

- Support for `ext-background-effect-v1` (blur) was added in Mutter; apps must explicitly request it.
- Screen casting and remote desktop use PipeWire + portals (`org.freedesktop.portal.ScreenCast`, etc.) rather than direct compositor APIs where possible.
- Idle inhibition and related behavior route through Mutter's IdleMonitor and session inhibitors.

## Portals (preferred path)

Many session interactions (screenshots, screencasts, inhibit, settings) should prefer XDG Desktop Portals:

- `org.freedesktop.portal.Screenshot`
- `org.freedesktop.portal.ScreenCast`
- `org.freedesktop.portal.Inhibit`
- `org.freedesktop.portal.Settings`

Helix should implement the portal backends needed for GTK/libadwaita apps to function without modification.

Detailed protocol XML or behavioral notes will be added as missing behaviour is found.

## Session locking

The lock screen uses the standard `ext-session-lock-v1` protocol: while
locked, the compositor shows only the lock client's surfaces and sends input
only to them, and stays locked if the lock client dies. The lock screen's
fades (`contracts/dbus/org.gnome.ScreenSaver.md`, "Transitions") are drawn
by the shell in its own opaque lock surfaces: the compositor does not fade
them, and unlocking happens after the fade-out.

## Monitors and windows (Helix)

- The primary monitor is the one DisplayConfig marks primary: the one
  configured so, else the leftmost one that is on.
- Shell surfaces (layer surfaces) that do not name a monitor go on the
  primary monitor. Their reserved zones (panels) shrink the work area of
  that monitor only.
- New windows open on the monitor under the pointer (see
  "Window-management settings").
- Maximizing fills the work area of the monitor a window mostly covers;
  fullscreen covers that monitor, or the monitor the client asks for, or
  for an X11 app the monitors it names (`_NET_WM_FULLSCREEN_MONITORS`,
  see "X11 window states"), spanning several.
- Every `xdg_toplevel` (version 5 and later) is told Helix's capabilities
  (`wm_capabilities`: window menu, maximize, fullscreen, minimize), and
  (version 4 and later) `configure_bounds` gives the size of the work
  area of the monitor it opens on, sent again when that work area
  changes (a panel appears or goes).
- A new `xdg_toplevel` gets no configure, and no keyboard focus, before
  its initial (bufferless) commit. Whatever it asked for until then
  (maximized, fullscreen, parent, app id) and whatever Helix decided for
  it (focus, so the `activated` state; bounds; capabilities) goes out in
  one first configure answering that commit, as xdg-shell describes.
- Only the window with the keyboard is `activated`; every other window
  is not, hidden ones too (minimized, on another workspace). So a window
  shown and focused again (from the overview, the dock, the switcher)
  always gets a configure with `activated` set. Chromium-based apps
  (browsers, Electron apps) that minimized themselves draw nothing until
  such a configure comes; without it they stayed a still picture that
  took no input.
- Popup menus are kept inside the monitor their window mostly covers.
- When a monitor goes away (unplugged or turned off), its layer surfaces
  are closed (`closed` event), so the shell creates them again on the
  remaining monitors, and windows that no longer touch any monitor move
  onto the primary one. Maximized and fullscreen windows follow the size
  of the monitor they are on.
- A monitor is *in full screen* while its topmost window is fullscreen
  (dialogs of that window above it don't change this); a window
  fullscreen across several monitors is on each of them. There the
  top-layer shell surfaces are hidden: not drawn, not in screenshots or
  screencasts, and they take no pointer input or keyboard focus. This
  hides the panel, normal notification banners and other clients' bars
  over a full-screen game or video, as GNOME hides its top bar there
  (see "Layer shell for other clients").
  Overlay-layer surfaces stay above the full-screen window: OSDs
  (volume, brightness), menus, the overview and launcher, dialogs, and
  banners of critical notifications, which the shell puts on the overlay
  layer for this reason. *GNOME does not document which shell surfaces
  show over a full-screen window; Helix's choice:* the on-screen
  keyboard (`helix-osk`) stays shown, so the full-screen app can be
  typed into, and so do the dock and its reveal edge (`helix-dock`,
  `helix-dock-edge`), which the shell hides itself in full screen unless
  `autohide-in-fullscreen` lets the pointer reveal it (see "Dock").

## Tearing (Helix)

`wp_tearing_control_v1` (version 1) is offered to every client, as KWin
and wlroots-based compositors do; GNOME 51 does not offer it. A surface's
presentation hint (`vsync` by default, or `async`) is double-buffered:
it applies with the surface's next commit, and destroying the
`wp_tearing_control_v1` puts `vsync` back at the next commit. A second
control object for a surface that has one is the protocol error
`tearing_control_exists`; one whose surface was destroyed is inert.

*The protocol leaves when to tear to the compositor; Helix's choice:* a
monitor's frame is flipped asynchronously (not waiting for vblank, so it
may tear) only when all of these hold, checked for every frame:

- `org.helixdesktop.shell allow-tearing` is on (the default;
  `contracts/gsettings/org.helixdesktop.shell.md`);
- the session runs on the DRM backend and the GPU says it can flip
  asynchronously: `DRM_CAP_ATOMIC_ASYNC_PAGE_FLIP` with atomic
  modesetting (Linux 6.8 and later), `DRM_CAP_ASYNC_PAGE_FLIP` with
  legacy modesetting;
- the monitor is in full screen (see "Monitors and windows"), and its
  full-screen window is the topmost window there and has the keyboard;
- a surface of that window (the toplevel or a subsurface; for an X11
  window, the surface Xwayland gives it) asks for `async`;
- nothing else is drawn over it: no top-layer surface shown in full
  screen (the on-screen keyboard, the dock or its edge), no overlay-layer
  surface (OSDs, menus, notifications, other clients' HUDs), not locked,
  the magnifier off;
- the pointer image is not shown on that monitor (games hide or lock the
  pointer), and no window or shell animation runs.

Otherwise the frame waits for vblank, as always. Helix composites every
frame (there is no direct scanout of the game's buffer); an asynchronous
flip swaps the composited frame. When the driver refuses an asynchronous
flip (drivers take only some plane changes asynchronously), the same
flip is made again waiting for vblank. Presentation feedback for a torn
frame leaves out the `vsync` flag. The headless and nested backends keep
the hint and ignore it. The compositor logs each monitor's change into
and out of asynchronous flips ("asynchronous page flips"), and at start
whether the GPU can.

**X11 games.** *Helix's choice:* Helix does not read X11 conventions such
as `_VARIABLE_REFRESH` (Mesa's variable refresh rate opt-in, which says
nothing about tearing). Xwayland (23.2 and later) uses
`wp_tearing_control_v1` itself: an X11 game presenting without vsync
(Present's asynchronous flips, e.g. vsync off in the game's settings)
makes Xwayland set `async` on its window's surface, which the rules
above then treat like a Wayland game's.

Not yet tried on real hardware (helixdesktop/desktop#110): the asynchronous
path is unit-tested (the decision, the capability check against a fake
device) and the hint headless, but no DRM device has flipped
asynchronously under Helix yet.

## Animations (Helix)

The compositor animates windows, shell surfaces and workspace switches
(it draws them; apps are not involved). Each animation eases out (cubic):
fast at first, slowing to the end.

| What | When | How | Length |
|------|------|-----|--------|
| Window opens | first shown, or brought back from minimized | fades in from transparent while growing from 90 % to full size about its center | 200 ms |
| Window closes | its app takes it away (`xdg_toplevel` destroyed, X11 window unmapped) | its last image fades out while shrinking to 90 % | 150 ms |
| Window minimized | | its last image shrinks to 20 % while moving to the bottom middle of its monitor (where the dock is) and fading out | 250 ms |
| Window changes place | maximized, tiled to a side, made full screen, or restored from any of these (also when the work area changes under a maximized or tiled window) | drawn in a rectangle going from where it was to where it goes; whatever the window shows meanwhile (its old or new size) is stretched to fill it | 250 ms |
| Workspace switch | | the old workspace's windows slide out a monitor's width the other way while the new one's slide in (switching to the next workspace: from the right) | 250 ms |
| Shell surface | overview, launcher, menus, dialogs, notifications and other `zwlr_layer_shell_v1` surfaces appear or go away | fade in / out | 150 ms |

- The panel, the dock (and its edge), the on-screen keyboard and the
  backgrounds appear and go away without animation.
- The last image of something going away is the textures of its surfaces
  at that moment; a window whose surfaces are already gone (for example,
  its app crashed) disappears without animation.
- Windows on every workspace do not slide. Window title bars Helix draws
  for X11 windows are not animated, except that they follow a window
  changing place (drawn at the rectangle's width).
- Changing place again part way starts from where the window is drawn
  at that moment. With `reduced-motion` a window changes place at once.
- Screenshots and screen casts show the scene as it is, not mid-animation
  states of windows going away.
- `org.gnome.desktop.interface enable-animations` false: no animations.
- `org.gnome.desktop.a11y.interface reduced-motion` `reduce`: fades only
  (nothing grows, shrinks or slides; a workspace switch crossfades).
- `HELIX_ANIMATION_SLOWDOWN` in the compositor's environment (a factor
  from 1 to 100) makes every animation that many times longer, for
  testing.

## Window frames (Helix)

Like GNOME, Helix draws a frame (title bar) only for X11 windows; Wayland
apps draw their own frames. As mutter, Helix does not offer
`xdg-decoration` (`zxdg_decoration_manager_v1`) at all: apps that look
for it fall back to drawing their own frame, which they move and resize
with `xdg_toplevel.move` and `resize` (see "Wayland apps moving and resizing
their windows"). Offering it while drawing nothing would leave windows
that ask for server-side decorations without any frame: Chromium, for
one, asks for them for its popups whenever the protocol is offered and
then draws none itself (helixdesktop/desktop#316). Apps that draw no
frame of their own without it (e.g. mpv, imv) stay frameless, as on
GNOME.

An X11 window gets a title bar along its top edge, outside the window's
own area, unless it asks for none (the Motif `_MOTIF_WM_HINTS` property
without decorations, as apps drawing their own title bar set), is
fullscreen, or is override-redirect (menus, tooltips). Placing,
maximizing and keeping windows inside the work area count the title bar
as part of the window, so it never ends up under the panel.

The title bar is 34 logical pixels high and shows:

- the window title (`_NET_WM_NAME`, else `WM_NAME`), centered and shortened
  with an ellipsis when it does not fit, dimmed while the window does not
  have focus;
- buttons as `org.gnome.desktop.wm.preferences button-layout` says: names
  before the colon go in the left corner, after it in the right corner, in
  order. `minimize`, `maximize` and `close` are shown, `spacer` adds a
  gap, other names (`appmenu`, `menu`, `icon`, unknown ones) are left out,
  and a repeated name is shown once. Without a colon every button goes on
  the left.

Text uses the font of `titlebar-font`, or with `titlebar-uses-system-font`
the family and size of `org.gnome.desktop.interface font-name`, drawn
bold. Colors are light, or dark with `org.gnome.desktop.interface
color-scheme` `prefer-dark`. Settings changes apply at once.

Clicks on the title bar:

| Click | Effect |
|-------|--------|
| left on a button, released on it | minimize; maximize or restore; close (`WM_DELETE_WINDOW`, as the client's own close) |
| left elsewhere | focus and raise; dragging moves the window (a maximized window is restored once the pointer has moved, under the pointer) |
| two left clicks within `org.gnome.desktop.peripherals.mouse double-click` milliseconds | `action-double-click-titlebar` |
| middle | `action-middle-click-titlebar` |
| right | `action-right-click-titlebar` |

Actions: `toggle-maximize` maximizes or restores;
`toggle-maximize-horizontally` / `-vertically` fill the work area in that
direction only (or restore); `minimize`; `lower` puts the window below
all others; `menu` opens the window menu (see "Window menu and window
keys") at the pointer; `toggle-shade` rolls the window up to its title
bar, or back down; `none` does nothing.

A **shaded** window shows only its title bar: its contents are not drawn
and the pointer goes through where they were (to what lies below); its
frame's resize borders are gone. It keeps its size, place, workspace and
focus (keys still go to it). Shading is for windows Helix frames (X11
windows); it lasts until toggled again or the window closes. The X11
`_NET_WM_STATE_SHADED` state is not set.

Around a framed window (left, right, bottom, and above the title bar) is
an invisible border `org.gnome.mutter draggable-border-width` logical
pixels wide; dragging it with the left button resizes the window from
that edge or corner, and the pointer shows the matching resize cursor.
Corners are where two borders meet, extended along each edge by the
border width.

**Touch.** A finger on a frame does what the left button does, as mutter
does for its own frames, and the touch goes to no app, nor focuses the
window behind the frame: on the title bar it focuses and raises the
window, and dragging moves it (a maximized or tiled window is restored
once the finger has moved; edge tiling as with the pointer); two taps
within `double-click` milliseconds and 20 logical pixels of each other do
`action-double-click-titlebar`; on a border it resizes the window (not
while maximized); on a button it shows the button pressed while the
finger is on it, and acts only if the finger lifts on it (a touch
cancelled first, by a touch gesture or the session locking, does
nothing). A finger landing on a frame while another moves or resizes a
window is ignored.

A **long press** on the title bar is the touch counterpart of the right
click, as GTK's `GtkGestureLongPress` on its own header bars and
mutter's frames: a finger held there for 500 ms (GTK's
`gtk-long-press-time` default; no GNOME setting changes it) without
lifting or moving more than `org.gnome.desktop.peripherals.mouse
drag-threshold` logical pixels on either axis does
`action-right-click-titlebar`, so the window menu (the default) opens at
the finger. From then on the finger moves the window no more, and its
lifting does nothing, nor counts as a tap toward a double tap. A finger
that moves past the threshold first is dragging the window and opens no
menu; one lifted sooner is a tap. The window menu then works by touch as
the shell's other menus do: a tap on an entry chooses it, a tap beside
the menu closes it, choosing nothing (helixdesktop/desktop#299). There
is no touch counterpart of the middle click. *GNOME does not document
this; Helix's choice:* the 20 pixels (GTK's double-click distance, 5,
times four for a finger).

`ScreenshotWindow` with `include_frame` true includes the title bar.

**X11 windows with transparency.** Helix's window manager owns the
compositing manager selection (`_NET_WM_CM_S0`), so X11 apps know their
windows are composited, and an X11 window with an alpha channel (a
32-bit ARGB visual) is blended over what is behind it, its alpha kept:
Helix's own X11 window manager doesn't reparent X11 windows into frame
windows (the title bar Helix draws for X11 apps is drawn by the
compositor, and announced in `_NET_FRAME_EXTENTS`), so a window keeps its
own depth and visual; Smithay's window manager, the default until
helixdesktop/desktop#191 switches, reparents into a frame window of the
window's own depth and visual. GTK's rounded client-side decorations
show the desktop outside their rounding, as on Wayland.
*GNOME does not document this; Helix's choice:* `_GTK_FRAME_EXTENTS` is
not in `_NET_SUPPORTED`, so GTK draws X11 windows without its
client-side shadow (GTK 3 uses its square "solid" decorations; GTK 4
keeps the rounded corners), and an X11 window's own size is its visible
size for placement, maximizing, tiling and snapping.

**Xwayland going away.** When Xwayland exits during the session (it
crashed or was killed), its windows are gone from the window list and an
X11 app's clipboard is cleared; a second later it is started again on
the same display (the exported `DISPLAY` and `XAUTHORITY` stay valid),
and X11 apps run again. *Helix's choice:* at most 3 times a minute;
after that X11 apps do not run until the next session.

**The X11 window manager failing to start.** If the X11 window manager
the session asks for (`HELIX_XWM`: Smithay's or Helix's own) fails to
start, the other one takes over, and X11 apps run. Xwayland is started
again on the same display, which no other X server can take meanwhile,
so the exported `DISPLAY` and `XAUTHORITY` are valid from the start.
The other window manager is used for the rest of the session, also
when Xwayland is started again later. The compositor's log names the
one that failed, the reason, and the one that took over. *Helix's
choice:* the switch is tried once: if the other window manager fails
too, X11 apps do not run until the next session. Nothing beyond the log
tells the user (helixdesktop/desktop#270).

**The active X11 window.** `_NET_ACTIVE_WINDOW` on the root window names
the X11 window with the X input focus, and is None while a Wayland
window (or nothing) has keyboard focus. An X11 app asking for its window
to be activated is handled as an activation request (see "Windows
wanting attention").

**X11 window states.** An X11 app may ask, with `_NET_WM_STATE` (set
before mapping, or as a client message before or after): `MAXIMIZED_HORZ` and
`MAXIMIZED_VERT` together, `FULLSCREEN`, `ABOVE` (Always on Top, as the
window menu's; Helix's Always on Top is shown back in the window's
`_NET_WM_STATE`), and `MODAL` (a modal dialog for the window it is
transient for: focus meant for that window goes to the dialog, as for
Wayland dialogs). A window asking for `SKIP_TASKBAR` is left out of the
window list the shell is given (overview, dash, switcher), as GNOME
Shell leaves such windows out. *Helix's choice:* `BELOW`, `STICKY` and
`SHADED` are not supported (nor advertised in `_NET_SUPPORTED`).
As mutter, client messages sent before the window is shown count on top
of the property the app set itself, in the order sent (a message
removing a state the property sets removes it).
An app may name the monitors its full screen covers with
`_NET_WM_FULLSCREEN_MONITORS` (EWMH: top, bottom, left and right
monitor, by Xinerama index), before or while it is full screen, or
before it is shown. As mutter, a full-screen window then covers from
the top monitor's top edge to the bottom one's bottom edge and from the
left one's left edge to the right one's right edge: one monitor when all
four are the same (a game choosing its monitor), or several (a flight or
racing simulator across two), each of them in full screen (its top-layer
shell surfaces hidden, see "Monitors and windows"). Helix keeps the
property on the window as EWMH asks. The indices are Xwayland's Xinerama
(and RandR monitor) order, which is the order Helix advertised its
`wl_output`s, not their places or which is primary; Helix looks them up
in Xwayland's list, as the app does. A list naming a monitor that isn't
there is dropped (the property removed), and the window is full screen
on its own monitor; so it is when a monitor it names is unplugged or
moved. This is done by Helix's own X11 window manager; Smithay's, the
default until helixdesktop/desktop#191 switches, doesn't advertise it.

**X11 workspaces.** Helix tells X11 apps about its workspaces as EWMH
desktops (`_NET_NUMBER_OF_DESKTOPS`, `_NET_CURRENT_DESKTOP`, and each
window's `_NET_WM_DESKTOP`, 0xFFFFFFFF for a window on every workspace),
and keeps a window's `_NET_WM_DESKTOP` saying where it is; the property
is removed when the window is withdrawn. As mutter, an app (or a saved
session) may choose the workspace a window opens on, by setting
`_NET_WM_DESKTOP` before mapping it or by a `_NET_WM_DESKTOP` client
message before then (the message wins over the property): a workspace
there is puts the window there, hidden until that workspace is shown and
without taking the focus; 0xFFFFFFFF puts it on every workspace (as
Always on Visible Workspace); any other number leaves it on the active
workspace, and the property is written back as it is. Once shown, a
`_NET_WM_DESKTOP` message moves the window to that workspace (or every
one), and a pager's `_NET_CURRENT_DESKTOP` message switches workspace.
This applies to the windows Helix frames (normal windows, dialogs);
splash screens, notifications and docks open on the active workspace.
This is done by Helix's own X11 window manager; Smithay's, the
default until helixdesktop/desktop#191 switches, ignores the workspace
a window asks to open on.

**Wayland apps moving and resizing their windows.** A Wayland app may
start a move or resize of its own window (`xdg_toplevel.move` /
`resize`, from its own header bar or from the resize border GTK and
libadwaita keep in the shadow outside the window geometry: input there
reaches the app, as the input region says). As mutter and wlroots, the
serial may be that of a pointer button press or of a touch down
(`wl_touch.down`, as GTK and Qt send on a touch screen) that is still
held, on a surface of that app; anything else (another app's serial, a
released button's or a lifted touch's) is ignored. The window then
follows that pointer or touch point until the button is released or the
finger lifts (the app is sent that release or lift; other touch points
go nowhere meanwhile). A move by touch works as one by the pointer: a
maximized or tiled window is restored once the finger has moved, and
edge tiling previews and applies on lift. A resize asks the app for each
new size (state `resizing`, which is unset when it ends), and dragging a
top or left edge keeps the opposite edges in place once the app draws at
that size. A touch cancel or the session locking ends it where it is.

**X11 apps moving and resizing their windows.** An X11 app may start a
move or resize of its own window (`_NET_WM_MOVERESIZE`, from its own
title bar or border, as Steam, Chromium, Firefox and GTK apps drawing
their own decorations do). As mutter and wlroots, the move (direction 8)
or resize (directions 0 to 7) follows the pointer when a button is held,
else the touch point that is down when the app asks (a touch screen),
until that button is released or that finger lifts; with neither, the
request is ignored. A move by touch works as one by the pointer: a
maximized or tiled window is restored once the finger has moved, and
edge tiling previews and applies on lift. A resize starts from the size
the window was last given (not the one it has drawn so far). Direction
11 (cancel), or the session locking, ends it where it is. Directions 9
and 10 (keyboard resize and move) work as the window menu's Resize and
Move. This holds with either X11 window manager.

**X11 windows that start hidden.** An X11 window asking to start
minimized (`WM_HINTS` initial state Iconic) opens minimized, as GNOME
does. As mutter, where a new X11 window starts (minimized, on another
workspace, or both) is decided before it is first shown, and it is put
straight there: a window starting minimized is mapped with `WM_STATE`
Iconic and `_NET_WM_STATE_HIDDEN`, never Normal first; one starting on
another workspace only ever has that workspace in `_NET_WM_DESKTOP`.
Neither is given the focus on the way (no `WM_TAKE_FOCUS`, X input
focus or `_NET_WM_STATE_FOCUSED`), the window that has the focus keeps
it (`_NET_ACTIVE_WINDOW` unchanged), and the shell's window list never
shows it focused, shown or on the active workspace. A window starting
on another workspace is the one focused when that workspace is shown
(it is on top there); one starting minimized there stays minimized.
Smithay's window manager, which ignores the workspace, does this for
windows starting minimized.

**X11 window types.** By `_NET_WM_WINDOW_TYPE`, as mutter: a splash
screen (`SPLASH`) gets no title bar and is centered on the output under
the pointer; notifications, docks, and tooltips or menus that are not
override-redirect (`NOTIFICATION`, `DOCK`, `TOOLTIP`, `DROPDOWN_MENU`,
`POPUP_MENU`, `COMBO`, `DND`) get no title bar and go where the app puts
them (kept on that output), also when the app moves them. Neither takes
keyboard focus when it opens, and neither is in the window list the
shell is given. Every other X11 window (normal, dialog, utility,
toolbar, menu) is framed and placed like a Wayland window.
When a normal X11 window is first shown, as mutter, a position the user
chose (`WM_NORMAL_HINTS` `USPosition`: `xterm -geometry +X+Y`, a saved
session) is kept, on a monitor as a move after it is shown is (below);
one the program chose (`PPosition`) is not, and Helix places the window
like a Wayland one. Dialogs and other transient windows go over their
parent either way. Once it is shown, a
window moving itself (Wine's `SetWindowPos`, installers, launchers) goes
where it asks, as in mutter: kept on a monitor, its title bar inside the
work area and at least 64 pixels of it on screen. An undecorated window
(`_MOTIF_WM_HINTS` asking for no decorations) covering a monitor exactly,
when it is shown or when it resizes itself to it, is full screen there
(borderless full screen, as SDL, Unity and Wine games do it), and leaves
full screen when it asks for any other size or place.

**X11 stacking.** The X server stacks X11 windows as Helix shows them:
a raised window goes above the other app windows (below override-redirect
menus), and hidden ones (minimized, on another workspace) go to the
bottom, so a drag between two X11 apps, or `XQueryPointer`, never finds an
invisible window above a visible one. A window's dialogs, X11 or Wayland,
stay above it when it is raised, as in mutter.

**X11 windows resizing themselves.** An X11 app may resize its window
(a `ConfigureRequest`); Helix keeps deciding where it goes. The size is
kept within the window's own `WM_NORMAL_HINTS` minimum and maximum.
While the window is fullscreen, maximized or tiled, it keeps its size,
as in mutter (games set their video mode's size after going fullscreen),
and the size it asked for is the one it gets when restored.

**The clipboard between X11 and Wayland apps.** X11 apps read the
clipboard and the primary selection whenever they ask, whatever window
has focus, as in GNOME (`xclip -o` run from a Wayland terminal, X11
clipboard managers): X11 offers no isolation between its clients
anyway. Wayland apps are offered the selection while they have keyboard
focus, as the protocol says.

**The clipboard after its app exits.** As in GNOME (mutter's
`MetaClipboardManager`), the clipboard stays when the app that copied
goes away (helixdesktop/desktop#284). Whenever an app, Wayland or X11,
sets the clipboard, the compositor reads and keeps a copy: the best text
type it offers (`text/plain;charset=utf-8` first, then `UTF8_STRING`,
then plain text), at most 4 MiB as in mutter, and the best image type
(`image/png` first, then SVG, WebP, JPEG, GIF, BMP, TIFF), at most
16 MiB (mutter keeps up to 200 MiB, and one type only). Each read runs
off the compositor's thread, gives up when the app writes nothing for
5 seconds or after 30 in all, and a newer selection cancels it. When the
owner goes away (its Wayland client disconnects, or destroys the copy's
source while it runs on, helixdesktop/desktop#305; the X11 owner's window
is destroyed or its connection closes, or Xwayland itself goes away,
helixdesktop/desktop#306) and the copy was complete, the compositor owns
the clipboard with it, for Wayland and X11 apps alike (X11 apps again
once Xwayland is back):
UTF-8 text is offered under every text type, plain text as
`text/plain`, an image under its own type. A newer copy replaces it.
Not kept, unlike mutter, which restores even then: a clipboard an app
cleared on purpose (Wayland `set_selection(NULL)`, X11
`SetSelectionOwner(None)`), which stays empty. Not kept either: a type
over its limit (not offered afterwards, so a paste of it can't come cut
off), other types, the primary selection (as mutter), and a copy marked
secret (`x-kde-passwordManagerHint`, whatever its value: KeePassXC and
KDE's password managers mark their copies so; mutter keeps those), which
goes with its app. A copy that isn't kept, and a Wayland app's primary
selection, are no longer offered to X11 apps (nor to the shell and
remote desktop sessions) once their source is gone. Nothing of what is
kept is logged, only how many types and bytes.

X11 apps find a clipboard manager, which mutter isn't: the compositor's
own X connection owns `CLIPBOARD_MANAGER` (announced with `MANAGER`,
ICCCM 2.8) whichever window manager runs, and answers `SAVE_TARGETS`
(freedesktop.org's ClipboardManager specification), which GTK 3 and Qt
send as they exit and wait up to 10 seconds for: saved once the copy is
kept (at most 8 seconds later), refused when nothing is (secret, too
large, no text or image). The targets the app lists are not read: the
compositor keeps what it keeps of every copy. `TARGETS` on
`CLIPBOARD_MANAGER` lists `TARGETS` and `SAVE_TARGETS`.

An X11 app that takes the clipboard and never says what it offers (its
`TARGETS` unanswered, a hung app) leaves nothing to paste: after
3 seconds the copy before it is no longer offered to Wayland apps
(helixdesktop/desktop#270).

**Drag and drop between X11 and Wayland apps.** Drags go both ways, as
in GNOME: an X11 app (XDND) dragging onto a Wayland window is offered to
it as a `wl_data_device` drag, and a Wayland app dragging onto an X11
window drives XDND to that window (`XdndEnter`, `XdndPosition`,
`XdndDrop`; the data through `XdndSelection`). While an X11 drag is
over a Wayland window, the window manager's XDND-aware window covers
the screen for the X11 app to talk to; over an X11 window it steps
aside, and the two X11 apps drag between themselves as on any X
server.

## Window menu and window keys (Helix)

The window menu opens for a window when the app asks for it
(`xdg_toplevel.show_window_menu`, e.g. a right click on a GTK header bar),
on the `activate-window-menu` key (`org.gnome.desktop.wm.keybindings`,
default `<Alt>space`; for the focused window, at its top-left corner), and
as the `menu` title bar action of X11 frames. It lists, top to bottom:

- **Minimize**;
- **Maximize**, or **Restore** for a maximized window;
- **Move** and **Resize** (see below; not for maximized or fullscreen
  windows);
- **Always on Top** (checked when on): the window stays above windows
  that are not;
- **Always on Visible Workspace** (checked when on; `toggle-on-all-workspaces`);
- **Move to Workspace Left** / **Right**, when there is one that way;
- **Move to Monitor Left** / **Right** / **Up** / **Down**, when there is a
  monitor that way;
- **Close**.

The menu closes on a choice, Escape, or a click outside it.

Keyboard, in the window menu and the shell's other menus (the panel's
input source, accessibility, status icon and extension menus, the
dock's and app grid's menus, the background menu):

- A menu asked for with a key (`activate-window-menu`, Enter on a panel
  item while the panel has the keyboard, Shift+F10 or Menu in the app
  grid) starts with its first enabled entry selected; opened by the
  pointer, nothing is selected until the pointer or a key moves. The
  window menu event of `helix_window_list_v1` (version 10) carries a
  `keyboard` state bit for this.
- Down and Up select the next and previous entry, wrapping; Home and
  Page Up the first, End and Page Down the last. Disabled (dimmed)
  entries are skipped and do not light up under the pointer.
- Typing a letter or digit selects the next entry (after the selected
  one, wrapping) whose label starts with it.
- Right opens the selected entry's submenu (only on a submenu entry);
  Left goes back from a submenu (only there).
- Return, keypad Enter or Space chooses the selected entry; Escape closes.

**Move** and **Resize** follow the pointer without a button held: Move
keeps the window where the pointer took it, Resize moves the window's
bottom-right corner. A click ends it; Escape puts the window back as it
was. The keyboard works too: the arrow keys move the pointer (so the
window, or its corner) by 10 logical pixels, 1 with Control held;
Return, keypad Enter or Space ends it as a click does. Meanwhile key
presses do not reach apps.

Keys from `org.gnome.desktop.wm.keybindings` acting on the focused window:

| Key | Effect |
|-----|--------|
| `close` | close it, as its own close button would |
| `minimize` | minimize |
| `maximize`, `unmaximize`, `toggle-maximized` | maximize, restore, or switch |
| `maximize-horizontally`, `maximize-vertically` | fill the work area in that direction (again: restore) |
| `toggle-fullscreen` | fullscreen or back |
| `toggle-above`, `always-on-top` | switch Always on Top |
| `begin-move`, `begin-resize` | Move / Resize as from the menu |
| `move-to-monitor-left` / `-right` / `-up` / `-down` | to the nearest monitor that way, keeping its place relative to the work area (maximized and fullscreen windows stay so) |
| `move-to-center` | center it in its work area |
| `move-to-side-n` / `-s` / `-e` / `-w`, `move-to-corner-ne` / `-nw` / `-se` / `-sw` | against that edge or corner of the work area |
| `raise`, `lower`, `raise-or-lower` | above all windows, below all, or whichever it is not (lowering focuses the new top window) |
| `show-desktop` | minimize every window on the workspace; again (before any is shown) shows them back |

## Background menu

As in GNOME Shell (`js/ui/backgroundMenu.js`), the desktop background has
a menu. It lists, top to bottom:

- **Change Background…**: opens Settings at its background panel;
- a separator;
- **Display Settings**: opens Settings at its displays panel;
- **Settings**: opens Settings.

**When it opens.** On the desktop background only: the shell's
`helix-background` surface of any monitor, or an empty spot (no icon) of
the desktop icons surface (`contracts/gsettings/background.md`,
"Desktop icons"), which GNOME's background menu is under too when Desktop
Icons NG is not installed. Windows, the panel, the dock, the overview,
the app grid and the shell's other surfaces above the background keep
their own clicks, so it never opens over them; nor on the lock screen,
whose background is another surface.

- A press of the secondary (right) button opens it at once, at the
  pointer (GNOME opens on the press too).
- A long press opens it at the point pressed: the primary button or a
  touch held for 500 ms without moving more than 8 logical pixels. A
  release or a longer move first is an ordinary click, and does
  nothing. *GNOME does not document this; Helix's choice:* the times
  Clutter's long-press gesture defaults to (`long-press-duration` 500 ms,
  the drag threshold of 8 pixels).
- No key opens it. GNOME's background takes no keyboard focus, so it has
  no Menu or Shift+F10 binding there; Helix has none either. Once open,
  the menu is used with the keyboard like the shell's other menus (see
  "Window menu and window keys").

It opens below and to the right of the point (left in a right-to-left
interface), kept on that monitor, and closes on a choice, Escape or a
click outside it. It is a `menu` named `Background` on the accessibility
bus (`contracts/dbus/org.a11y.atspi.md`).

**What the entries start.** Choosing an entry closes the overview or app
grid, if open, and starts Settings as the shell starts apps (each in its
own scope; `contracts/dbus/org.gnome.SessionManager.md`).
*GNOME does not document this; Helix's choice:* the settings app is chosen as for quick settings' Settings button:
Helix's settings app when `helix-settings-app` is installed, started as
`helix-settings-app background`, `helix-settings-app display` and
`helix-settings-app`; else GNOME's desktop files, as GNOME Shell starts
them: `gnome-background-panel.desktop`, `gnome-display-panel.desktop`
and `org.gnome.Settings.desktop` (each falling back to
`gnome-control-center background` / `display` / no argument when its
desktop file is missing). As in GNOME, the entries are shown even when
no settings app is installed; choosing one then only logs a warning.

The labels are GNOME's messages ("Change Background…" with a real
ellipsis, "Display Settings", "Settings"), translated through the shell's
catalogue.

## Tiling (Helix)

`org.gnome.mutter.keybindings` `toggle-tiled-left` and `toggle-tiled-right`
(defaults `<Super>Left`, `<Super>Right`) tile the focused window: it fills
the left or right half of its monitor's work area (its title bar, if
Helix draws one, included). The same key again restores the window's
earlier size and place; the other key moves it to the other half. Like a
maximized window, a tiled window follows its work area when that changes,
restoring it returns it to where it was before, and dragging it restores
it once the pointer has moved. Wayland apps are told which edges are tiled
(`xdg_toplevel` states `tiled_left`/`right`/`top`/`bottom`); tiled windows
are not reported as maximized.

With `org.gnome.mutter edge-tiling` true, dragging a window (by its title
bar, its own drag area, or `<Super>`+drag) until the pointer touches the
left or right edge of a monitor, where no other monitor continues,
previews the half it would fill (a translucent rectangle); releasing there
tiles it. Touching the top edge previews and then maximizes. Moving away
from the edge drops the preview.

**Dragging a maximized (or tiled, or full-screen) window**, however the
drag started (a title bar Helix draws, an app's own title bar or drag
area through `xdg_toplevel.move` or `_NET_WM_MOVERESIZE`, or
`<Super>`+drag), restores it once the pointer has moved 8 pixels, under
the pointer: the restored window keeps the pointer at the same fraction
of its width, and as far below its top as when grabbed (so a title bar
stays under the pointer), or, grabbed lower than the restored window is
tall, at the same fraction of its height. It is placed from the size it
is restored to, not the size the app still has until it redraws, and
never back where it was before it was maximized; it then follows the
pointer, onto any monitor. *Mutter also restores under the pointer; the
8-pixel threshold and the height rule are Helix's choice.*

The compositor itself handles:

- `org.gnome.mutter.keybindings` `switch-monitor` (default Super+P and
  `XF86Display`): the display switcher (`org.gnome.Mutter.DisplayConfig.md`,
  "Display switcher"). Not while the session is locked.

- `org.gnome.mutter.wayland.keybindings` `switch-to-session-1` … `-12`
  (default Ctrl+Alt+F1 … F12): switch to that virtual terminal (bare
  hardware only). They also work while an app inhibits shortcuts and
  while the session is locked.
- `org.gnome.mutter.keybindings` `rotate-monitor` (default
  `XF86RotateWindows`): turns the built-in panel to the next quarter turn
  (DisplayConfig transforms 0 → 1 → 2 → 3 → 0; a flipped panel stays
  flipped), applied like automatic rotation
  (`org.gnome.Mutter.DisplayConfig.md`, "Automatic rotation"), even
  while `orientation-lock` is on. Nothing happens without a built-in
  panel or while locked.
- `cancel-input-capture` (default `<Super><Shift>Escape`): ends an input
  capture (`org.freedesktop.impl.portal.md`, "InputCapture").
- Ctrl+Alt+Backspace always quits Helix; it cannot be changed.

Changes to these keys apply at once.

## Window-management settings (Helix)

Helix follows these keys of `org.gnome.desktop.wm.preferences` and
`org.gnome.mutter`; changes apply at once.

**Focus.** `focus-mode` `click` (default): clicking a window focuses it.
`sloppy`: the window the pointer moves into gets focus (moving over the
desktop or the panel changes nothing). `mouse`: as `sloppy`, and moving
the pointer onto the desktop also takes focus away. With
`focus-change-on-pointer-rest` (in `sloppy`/`mouse`), focus changes only
once the pointer has rested for 150 ms. Focus by pointer does not raise,
unless `auto-raise` is on: then the window is raised after
`auto-raise-delay` milliseconds if it still has focus. With
`raise-on-click` false, clicking a window's own area focuses it without
raising it; clicks on title bars Helix draws, and modifier clicks, still
raise.

**Modifier clicks.** Holding `mouse-button-modifier` (default `<Super>`;
empty or unparsable: off): a left drag moves the window, a middle drag
resizes it, a right click opens the window menu; with
`resize-with-right-button` the right drag resizes and the middle click
opens the menu. A resize moves the corner nearest the pointer (the window
is split into quarters). These clicks are not passed to the app.

**New windows.** They open on the monitor under the pointer, cascading
from the top-left corner of its work area, or centered in it with
`center-new-windows`. With `auto-maximize`, a new window covering more
than 80% of the work area's area (title bar included; mutter's
`MAX_UNMAXIMIZED_WINDOW_AREA`) opens maximized, unless it cannot be
resized (equal minimum and maximum sizes). This catches apps restoring a
size saved where they could not see the panels: Slack on Wayland comes
back at 1920x1018 below a 32 px panel on a 1920x1080 monitor, which
placed as is leaves a band of the desktop above its menu bar. A window
that asks to be maximized, fullscreen or tiled before its first frame
(`xdg_toplevel.set_maximized` before its first buffer) is not placed
again when that frame arrives, whatever size the frame has: it stays
where taking it over put it, so its window geometry (not the shadow
margin around it) starts exactly at the work area's top-left corner. Dialogs
(windows with a parent) open centered over their parent; with
`attach-modal-dialogs`, a modal dialog (`xdg_dialog_v1` modal) opens
centered at its parent's top edge and moves with its parent.
`focus-new-windows` `smart` (default): new windows get focus and go on
top; `strict`: a new window goes just below the focused window without
taking focus (it does get focus when no window has it).

**Modal dialogs.** Focus meant for a window with a modal dialog (a window
whose parent it is, made modal with `xdg_dialog_v1`, `gtk_surface1` or
X11 `_NET_WM_STATE_MODAL`) goes to that dialog, or to the dialog's own
modal dialog, as mutter's `meta_window_focus` does: an activation
(`xdg_activation_v1`), a click, the window switcher or the dock. The
window itself is still shown, un-minimized and raised, just below its
dialog. When a window becomes a modal dialog of the focused window
(modal set, or the parent set, also through `zxdg_importer_v2`), focus
moves to it: apps such as Electron's activate their window just before
telling whose dialog the new window is.

**Overlay key.** `overlay-key` (default `Super`, meaning either Super
key; otherwise a key name such as `Super_R`; empty: none) pressed and
released alone shows the overview, or hides it (see "Overview").

**Bells.** An app rings the bell with `xdg_system_bell_v1`; an X11 app
rings it through XKB (the compositor's own Xwayland connection selects
XKB bell notifications on the core keyboard; the notification's window
is the app's window, none for 0). With
`audible-bell` the `bell` sound of the sound theme plays (subject to
`org.gnome.desktop.sound event-sounds`). With `visual-bell`,
`visual-bell-type` `fullscreen-flash` flashes the monitor of the window
(or of the pointer) white for a moment; `frame-flash` flashes the
window itself (the focused one when the app is unknown).

**Locate pointer.** With `org.gnome.desktop.interface locate-pointer`,
pressing and releasing `locate-pointer-key` (default `Control_L`) alone
shows shrinking circles around the pointer for half a second.

## Drags and click sounds (Helix)

- The shell's own drags (a dock icon, a window in the overview) start
  once the pointer has moved `org.gnome.desktop.peripherals.mouse
  drag-threshold` pixels (default 8) with the button down.
- With `org.gnome.desktop.sound input-feedback-sounds` and `event-sounds`
  on, a click on one of the shell's dialog buttons, quick settings or
  the dock plays the sound theme's `button-pressed`. Apps make their own
  feedback sounds (GTK reads the key; X11 apps get it as XSETTINGS).
  Which of its controls GNOME's shell makes sounds for is not documented
  here.

## Run a command (Helix)

`org.gnome.desktop.wm.keybindings panel-run-dialog` (default Alt+F2)
opens a dialog, "Run a Command", with a text field "Enter a Command" and
"Cancel" / "Run" (Return runs, Escape cancels). Not with
`org.gnome.desktop.lockdown disable-command-line`.

- Up and Down in the field go back and forth through
  `org.gnome.shell command-history` (oldest first; Down past the newest
  empties the field). Tab completes the first word to the longest prefix
  the matching programs on `$PATH` share (and a space after a single
  match).
- What was typed (a leading `~/` is the home folder):
  - nothing: the dialog closes;
  - a URI (`scheme://…`) or an existing folder's absolute path: it opens
    with its default app;
  - anything else: a command line, split as a shell would split it
    (quotes, no variables or pipes) and started as an app launched from
    a command line; when its program is not on `$PATH` (or is not an
    existing file), the dialog stays with "Command not found: <program>"
    in the warning color, and other failures show their message.
- A command that ran is added to the end of `command-history` (an earlier
  copy is removed; the newest 30 are kept).

GNOME's own run dialog (its special commands such as `r` and `lg`, and
how it completes) is not documented here; this one is Helix's.

## Windows wanting attention (Helix)

A window wants attention when:

- it asks to be activated (`xdg_activation_v1`, or GTK's
  `gtk_surface1.request_focus` with a token, or `present` without one)
  and Helix does not grant it. As mutter's user-time rule, a token has no
  fixed lifetime. Whether it may take focus is decided first when it is
  made, then again when it is used.

  When it is made, a token is granted only if either:
  - the shell made it: every app the shell launches (app grid, dash,
    dock, launcher, run dialog, desktop actions) gets a fresh token as its
    startup notification id (`XDG_ACTIVATION_TOKEN`/`DESKTOP_STARTUP_ID`
    for a spawned process, platform data `activation-token` and
    `desktop-startup-id` for a D-Bus activated one), as does a
    notification's action (`activation-token` in `ActivateAction`/
    `Activate` platform data for GTK notifications, the
    `ActivationToken` signal before `ActionInvoked` for
    `org.freedesktop.Notifications`); or
  - when the client asked for it (`commit`), its `set_serial` was the
    serial of the seat's latest key press, button press or touch, that
    input went to a surface of the asking client, and `set_surface` named
    a surface of that client (as mutter checks).

  When it is used, a granted token takes focus unless either:
  - since it was made, the user pressed a key or button, or touched, in
    a surface of an app that is neither the one that made the token (the
    shell, for its launches, so clicks in the dock or the launcher don't
    count) nor the one whose window it activates. X11 apps, which share
    Xwayland's client, are told apart by their process (`_NET_WM_PID`)
    where it is known; or
  - it is two minutes old or more (*Helix's choice*; mutter has no cap).

  A slow app's first window, mapped long after the launch, still gets
  focus if the user did nothing elsewhere in between. A token is used
  up by the first activation with it.

  *Focused app:* a request is granted even without a good token (or with
  none) when the window with keyboard focus belongs to the same client as
  the window asking to be activated. This covers Chromium and Electron
  moving between their own windows, and mirrors the X11 rule below.

  *After a drop:* a drop is a user interaction with the app that takes
  it, though the user's latest press went to the drag's source. When a
  drag ends with a drop its target took (`wl_data_device.drop` on a
  Wayland client that accepted the offer, or `XdndDrop` on an X11 window
  that took the drag), that app's next request to activate one of its
  windows is granted whatever its token says (one naming the drag's
  `wl_data_device.enter` serial, its own last press, or no serial; no
  token at all; for an X11 app, a `_NET_ACTIVE_WINDOW` or startup id
  activation of the window dropped on, or of another window of its known
  process), if it comes within 5 s of the drop (*Helix's choice*).
  It ends at the app's first activation request, or at the next key
  press, button press or touch anywhere. Helix doesn't focus the drop
  target by itself: an app that doesn't ask keeps things as they are
  (GNOME doesn't move focus on a drop either). Such a grant is logged at
  debug level ("after a drop").

  Every other request (no token, an unknown or used token, an expired
  one, one followed by input in another app, one not for the latest
  press, or one asked for from another client's surface) only makes the
  window want attention, and focus stays where it is. The compositor
  logs each refusal at INFO with its reason and the window's app id.

  New windows are not affected: they get focus at their initial commit as
  `focus-new-windows` says, whatever they ask;
- an X11 window sets the urgency flag of its `WM_HINTS` (and stops
  wanting it when it clears the flag);
- an X11 client asks to add, remove or toggle
  `_NET_WM_STATE_DEMANDS_ATTENTION` on its window (a `_NET_WM_STATE`
  client message to the root window);
- an X11 client asks for its window to be activated (a
  `_NET_ACTIVE_WINDOW` client message) and Helix does not grant it.
  Helix grants it when the message says it comes from a pager (source 2,
  as `wmctrl -a` and `xdotool windowactivate` send), or when it names
  the window that has keyboard focus as the client's currently active
  window, or the focused window is an X11 window of the same known
  process (an app moving between its own windows); a granted request
  focuses and raises the window. It is granted too when the window's
  `_NET_STARTUP_ID`, or else its client leader's (`WM_CLIENT_LEADER`;
  GTK 3 sets it there when a running app presents a window for a new
  launch), is a token Helix grants, such as the shell's for an app it
  launched or woke: the X11 counterpart of activating with that token,
  which it uses up, by the same rule as a Wayland token (no input in
  another app since it was made, two minutes at most). A request from
  the app just dropped on is granted too, as *After a drop* above.
  *Helix's choice:*
  the request's X timestamp is not compared with the user's latest input
  (mutter's check); the token's user-time rule takes its place, so other
  requests only make the window want attention.

A window with keyboard focus never wants attention, and one stops when it
gets focus or closes. While a window wants it:

- a notification "<window title> is ready" (the app's name and icon from
  its desktop file, else the window's app id) is shown, following the
  app's notification settings; clicking it activates the window. It is
  withdrawn when the window stops wanting attention.
- the dock marks its app as urgent (as LauncherEntry urgency does, see
  "Dock").

How GNOME words its notification and which activation requests it turns
into attention are not documented here; these are Helix's.

## Launch feedback (Helix)

While an app the shell launched is starting, the pointer shows the theme's
`progress` cursor (an arrow with a spinner). Clicks and everything else
still work.

**Where it shows.** It shows wherever the pointer would show the plain
arrow (`default`):

- over the desktop;
- over the shell's surfaces, except where the shell asked for another
  cursor (a text beam, a hand).

Over app windows, including the title bars and edges Helix draws for
them, the app's own cursor shows. Mutter's busy cursor overrides only its
own stage (the shell and the desktop) in the same way. The busy pointer
doesn't show while the session is locked. It shows everywhere Helix's
pointer shows: on the monitors, in the nested window (as the host's
cursor), in screenshots that include the pointer, and in screen casts.

**What starts a launch.** For each launch, the shell makes an
`xdg_activation_v1` token, gives it the app's desktop file id
(`set_app_id`), and announces it with `gtk_shell1.notify_launch` before
handing it to the app ("Windows wanting attention"). Tokens that aren't
announced are not launches: a notification's action, focus passed between
apps. An X11 launcher's `_NET_STARTUP_INFO` "new:" message (below) also
starts one. As in mutter, any client may announce a launch. An id already
pending is not counted again, and at most 32 launches are followed (the
oldest is dropped). Launches overlap: the pointer is busy while any is
pending.

**What ends a launch.** The first of these ends it:

- **Its id is used** to activate a window: `xdg_activation_v1.activate`,
  `gtk_surface1.request_focus`, or an X11 `_NET_ACTIVE_WINDOW` request
  whose window has it as `_NET_STARTUP_ID`. That is also how a
  single-instance app hands a launch to its running copy.
  `gtk_shell1.set_startup_id` naming the id ends it too.
- **A new X11 window maps with the id as its `_NET_STARTUP_ID`,** set on
  the window itself or on its client leader.
- **A window of the launched app maps** that wasn't there when the launch
  started. "Of the launched app" means its Wayland app id, or its X11
  `WM_CLASS` class or instance, is the launch's desktop file id (without
  `.desktop`) or an X11 launcher's `WMCLASS`, ignoring case. *Helix's
  choice:* mutter matches only X11 `WMCLASS` this way; Helix also matches
  Wayland app ids, because many apps never use the token.
- **An X11 `_NET_STARTUP_INFO` "remove:"** carries its `ID`.
- **15 seconds pass** (mutter's timeout).

A launched process that exits early is not noticed; the timeout ends its
launch.

**X11 startup notification.** Helix reads the startup-notification
messages that X11 apps and launchers send on Helix's own X connection,
under either X11 window manager:

- **How they arrive.** Messages are `_NET_STARTUP_INFO_BEGIN` and then
  `_NET_STARTUP_INFO` client messages of format 8, sent to the root window
  with `PropertyChangeMask`, as libstartup-notification, GDK and Qt send
  them. Each carries 20 bytes.
- **How they're assembled.** The 20-byte pieces are joined per sending
  window until a NUL byte. A message is at most 4 KiB.
- **How they're read.** Each message is `new:`, `change:` or `remove:`
  followed by `KEY=VALUE` pairs separated by spaces. Double quotes group a
  value that holds spaces, and they may appear anywhere in it. A backslash
  escapes the next character, inside quotes or not.
- **What Helix does with them.** "new:" starts a launch (its `WMCLASS`
  counts for matching windows) and "remove:" ends one; "change:" is
  ignored.

*Helix's choice:* the pointer uses `progress`, not the "wait" cursor
mutter shows (a watch), because the desktop stays usable while an app
starts.

**The shell hears when its launches end.** When a launch ends, the
client that announced it with `gtk_shell1.notify_launch` gets
`helix_window_list_v1.launch_ended` (version 14) with the startup id and
why: `used` (its id was used, or an app set it with
`gtk_shell1.set_startup_id`), `window` (a new window of the app, or one
with the id as its `_NET_STARTUP_ID`, mapped), `removed` (X11 "remove:"),
`timed_out`, or `dropped` (more than 32 were pending; the oldest went).
Each launch is reported once, and only to the client that announced it,
on its window list (which only the shell has). Launches other clients
announce and X11 launchers' "new:" ones are not reported.

**Starting apps on the dock.** While a launch the shell announced is
pending, its app is shown as starting on the dock and in the overview's
dash ("Dock"). The shell keeps its own list of the launches it announced
(those with a desktop file id), and drops each when `launch_ended` names
it. If that never comes (a compositor without version 14, or one that
restarted), the shell gives up on its own a second after the
compositor's timeout (16 seconds). Like the busy pointer, this follows
startup notification: GIO hands the shell's token to apps whose desktop
file says `StartupNotify=true` (and to D-Bus activated ones), so an app
launched without one is not shown starting, as in GNOME Shell, whose
apps' "starting" state also comes from startup sequences.

## Unresponsive apps (Helix)

When a window gets focus, Helix checks that its app still responds: a
Wayland app with `xdg_wm_base.ping`, an X11 app with `_NET_WM_PING` (only
windows listing it in `WM_PROTOCOLS`; the app answers by sending the
message back to the root window). Without an answer within
`org.gnome.mutter check-alive-timeout` milliseconds (default 5000; 0 turns
checking off), the shell shows a dialog: "“TITLE” is not responding.",
"You may choose to wait a short while for it to continue or force the app
to quit entirely.", with **Wait** and **Force Quit**.

- **Wait** closes the dialog; if the app still has not answered after
  another `check-alive-timeout`, the dialog comes back.
- **Force Quit** ends the app: a Wayland app's process (the client's peer
  process) is killed with `SIGKILL`; an X11 app's connection to the display
  is closed (`XKillClient`).
- An answer from the app closes the dialog.
- *Helix's choice:* some X11 apps list `_NET_WM_PING` and never answer it
  (Zoom), even when idle. An X11 window (with its
  `_NET_WM_PID`) counts as not responding only once it has answered a
  ping before. This is per window, not per app: Zoom's start-up window
  answers, its main windows never do. If its first ping goes unanswered, it is not pinged again
  and no dialog is shown. Wayland apps must answer `xdg_wm_base.ping`,
  so for them every late answer counts.
- **Wait** is the dialog's default: Enter waits. Force Quit is a red
  (destructive) button and needs an explicit choice (a click, or Tab or
  Right to it and then Enter). See "Shell dialogs".

## Shell surfaces and the keyboard (Helix)

The shell's surfaces are `zwlr_layer_shell_v1` surfaces; who has the
keyboard follows their `keyboard_interactivity`:

- A top or overlay surface asking for `exclusive` gets the keyboard as
  soon as it is mapped (and after each commit, if something else took
  it), until it goes away or stops asking.
- A pointer button pressed (or a touch) on a window or the bare desktop
  while such a surface has the keyboard ends its claim: the keyboard
  goes to what was clicked, and the surface's later commits don't take
  it back. It gets the keyboard again when it is clicked, or when it
  stops asking for `exclusive` and then asks again. The shell, seeing
  the panel or dock lose the keyboard this way, leaves its keyboard
  mode (the focus ring goes away) as if Escape had been pressed.
  *wlr-layer-shell leaves this to the compositor and GNOME does not
  document it; Helix's choice:* a click elsewhere always ends the
  panel's or dock's keyboard mode.
- An `on_demand` surface gets the keyboard when a pointer button is
  pressed on it (a menu opened by a click), not when it appears. This
  holds on every layer: a press on the bare desktop where a bottom or
  background surface asking for `on_demand` (the desktop icons) takes
  input gives that surface the keyboard (windows lose it, as on any
  press on the desktop).
- A surface that has the keyboard and goes away, or commits asking for
  `none` (the panel after `switch-panels` ends), gives it back: to the
  topmost other top or overlay surface asking for `exclusive`, else to
  the top window.
- Quick settings and the notification list ask for `exclusive` when
  opened from the keyboard and `on_demand` when opened by the pointer;
  the other shell menus always ask for `exclusive`. The desktop icons
  surface asks for `on_demand`.

**The pointer.** As in mutter, when what is under a pointer that does not
move changes (a surface under it is mapped, goes away, or is raised or
lowered, as when a click on a window in the overview hides the overview),
the surface now under it gets `wl_pointer.enter` at once (and the one it
was on `leave`), so the next click or scroll reaches it without the
pointer moving first. While a grab holds the pointer (a button held on a
surface, a popup menu, a drag, a move or resize) it stays where the grab
puts it, and follows what is under it once the grab ends.

## Layer shell for other clients (Helix)

`zwlr_layer_shell_v1` is offered to every client, not only the shell, so
third-party bars, docks, wallpaper programs and game overlays (HUDs,
frame counters, chat or stream widgets) work. GNOME offers no layer shell
at all. *Helix's choice:* except to clients in an app sandbox, which do
not see the global: a Flatpak (`/.flatpak-info` in the client process's
root), a snap (an AppArmor label starting with `snap.`), any process
whose root directory is not the compositor's, or a client whose process
can't be told (no `SO_PEERCRED`). A layer surface could take the
keyboard at any time, and with it the clipboard, and draw convincing
system dialogs over everything. (`wp_security_context_v1` is not
offered; sandboxes connect to the ordinary socket.) Their surfaces follow
the same rules as the shell's:

- **Over a full-screen window** (see "Monitors and windows"): top-layer
  surfaces are hidden, so another client's bar doesn't cover a game or a
  video; overlay-layer surfaces stay above it, so an overlay tool puts
  its HUD on the overlay layer. Going full screen and back is not
  affected by them. The namespaces `helix-osk`, `helix-dock` and
  `helix-dock-edge` stay shown on the top layer whoever uses them.
- **Full-screen windows always cover their whole monitor.** Exclusive
  zones shrink the work area (maximized and tiled windows, placement),
  never a full-screen window. As the protocol says, a positive
  exclusive zone counts only for a surface anchored to one edge, or to
  one edge and both edges perpendicular to it; a surface not anchored,
  anchored to a corner, to two parallel edges or to all four reserves
  nothing.
- **Pointer and touch** go to the topmost surface whose input region
  holds the point. A surface with an empty (or partial) input region lets
  input through where it has none: to the full-screen game under a
  click-through HUD, as if the HUD were not there. Such a click is a
  click on the window below in every way: it focuses that window (ending
  a layer surface's `exclusive` keyboard claim, as below), and so does a
  touch. *wlr-layer-shell leaves this to
  the compositor; Helix's choice:* only the input region decides what is
  under the pointer, never what is drawn.
- **Keyboard**: as in "Shell surfaces and the keyboard". A surface asking
  for `none` (the default) never gets the keyboard, so a HUD doesn't
  take keys from the game; one asking for `exclusive` gets it at once and
  gives it back to the game when it asks for `none` again; `on_demand`
  gets it when clicked.
- **Presentation**: Helix composites every frame, full-screen windows
  included (there is no unredirection or direct scanout of a full-screen
  window), so an overlay appearing or going away never changes how the
  game is presented.

Tested headless with a full-screen client standing in for a game and a
third-party client with an overlay-layer HUD and a top-layer bar
(helix-desktop `crates/helix-comp/tests/game_overlay_headless.rs`).
MangoHud's `mangoapp` was not tried: distributions don't package it
(Debian's and Ubuntu's `mangohud` has only the Vulkan/OpenGL layer,
which draws into the game's own frames and needs no layer shell).

## Shell text fields and the clipboard (Helix)

The shell's own text fields are the launcher's search, the run dialog,
the prompts' fields, an agent's question, the file chooser's fields and
the lock screen's password. Except for the password fields, they edit
like GNOME Shell's entries (`StEntry`):

- **Caret.** Left and Right move the caret a character, and by a word
  with Ctrl. They go the way the arrow points, so they move back
  through a line that reads right to left. Home and End go to the
  ends. A word is a run of letters and digits; a word step skips the
  spaces and punctuation before the word.
- **Selection.** Shift with any of those keys selects. Ctrl+A selects
  everything.
- **Deleting.** Backspace and Delete remove the selection, else the
  character before or after the caret. With Ctrl, they remove back to
  the start of the word before the caret, or on to the end of the word
  after it. Typing replaces the selection.
- **Drawing.** The caret (2 px wide) is drawn where it is. The selection
  is highlighted in the accent color at half opacity. A text longer than
  the field scrolls to keep the caret in view.
- **Right to left.** Both the caret and the selection follow the text as
  it is drawn (the Unicode Bidirectional Algorithm), right to left
  inside Hebrew or Arabic words.
- **Launcher keys.** In the launcher, Up and Down, Page Up and Page Down
  move through the results, and Return opens the selected one. Escape
  leaves an open folder, else closes the launcher. Backspace (or
  Ctrl+Backspace) in an empty field leaves an open folder. Ctrl+D pins or
  unpins the selected app.
- **App grid keys.** While the search is empty, the arrow keys move in
  the app grid (see "App grid"), as in GNOME. Once something is typed,
  Left, Right, Home and End are the field's.
- **Password fields.** They have no caret of their own: they type at
  their end and Backspace removes the last character.
- **Input method.** The fields do not go through the input method
  (desktop#324).

The fields use the seat's `wl_data_device` clipboard like any client.
The clipboard's text is offered as `text/plain;charset=utf-8`,
`UTF8_STRING`, `text/plain` or `STRING`, and read in that order of
preference:

- **Copy, cut and paste.** Ctrl+C (or Ctrl+Insert) copies the selection
  and Ctrl+X (or Shift+Delete) cuts it; with nothing selected, nothing
  happens. Ctrl+V (or Shift+Insert) pastes over the selection at the
  caret, and the caret ends after the pasted text.
- **Password fields.** They take a paste at their end, but are never
  copied or cut.
- **One line.** Pasted text is one line: line breaks become spaces, and
  other control characters are dropped.
- **Middle click.** A middle click on the surface of the field the
  keyboard types into pastes the primary selection
  (`zwp_primary_selection_device_v1`) at the field's end, the same way.
  A password field takes it too.
- *GNOME does not document this; Helix's choice:* the shell never sets
  the primary selection.

## Shell dialogs (Helix)

The shell's centered question dialogs (ending the session, keeping
display settings, an unresponsive app, remote control, all keyboard
shortcuts for an app, turning on an extension) take the keyboard while
shown and have two buttons: the one that cancels on the left, the action
on the right.

- One button has the keyboard focus, drawn with the focus ring; Enter
  (or keypad Enter) or Space chooses it, Escape always cancels. Tab,
  Shift+Tab, Left and Right move the focus between the two buttons. The
  end-session dialog's "Install pending software updates" check box is
  a stop before Cancel for Tab and Shift+Tab (round); there Space
  toggles it and Enter answers with the default.
- The focus starts on the dialog's default, which never loses work or
  grants a permission:

  | Dialog | Default (Enter) |
  |--------|-----------------|
  | Log Out / Restart / Power Off (also "… Anyway") | the action |
  | Keep the new display settings? | Keep |
  | "… is not responding." | Wait |
  | Allow remote control? | Deny |
  | Allow APP to use all keyboard shortcuts? | Deny |
  | Turn on EXTENSION? | Cancel |

- The action button is accent-colored (the accent fill of the user's
  `accent-color`, `components/README.md`, "Accent color") when it is the
  default, red when it loses work (Force Quit, Log Out Anyway, Restart Anyway, Power Off
  Anyway), and neutral otherwise.
- Keys pressed during the first 300 ms after a dialog is first drawn (or
  after its question is replaced by another) are ignored: a key on its
  way to what had the keyboard does not answer it. Password prompts take
  typing at once; only Enter waits.
- On the accessibility bus the focused button is the one marked focused.
- **Prompts** (authentication, keyring, network secrets, run a command,
  and other prompts with fields): Tab and Shift+Tab move through the
  fields, each password field's "Show" button right after its field, the
  check boxes, then Cancel and the confirm button. On Cancel or the
  confirm button Left and Right move between them and Space presses the
  focused one; Space on "Show" shows or hides the password. Enter always
  answers with the confirm button (the default, in the accent style),
  Escape cancels. The buttons are rounded (as the question dialogs'),
  the focused one with the focus ring.

## Overview (Helix)

The overview shows the open windows of the active workspace and all the
workspaces. The primary monitor holds all of it; every other monitor
shows the active workspace's windows that are on it (by their middle),
laid out the same way. It is shown by the overlay key, by
`org.gnome.shell.keybindings toggle-overview`, and by setting
`org.gnome.Shell` `OverviewActive`; the same key again, Escape, or setting
`OverviewActive` false hides it. On the primary monitor it lies under the
panel, which stays in sight (its clock, status and privacy indicators
keep working); on the other monitors it covers the whole monitor. It
holds, from the top:

- **A search field**, drawn as the launcher's (see `components/README.md`,
  "Text fields"). Typing opens the application launcher with
  what was typed as its search (see "Window switching" for the launcher's
  window results).
- **Workspace thumbnails**, one per workspace in order, with rounded
  corners: a small picture of the primary monitor (its wallpaper, a solid
  color without one, black in high contrast) with the windows on that
  workspace where they are (minimized windows left out; windows shown on
  every workspace in all of them), the active workspace outlined in the
  accent. Clicking one switches to it; the
  overview stays open and shows that workspace's windows.
- **The active workspace's windows** (minimized ones and those on every
  workspace included) of this monitor, as pictures renewed about twice a
  second while the overview is open, in rows, each keeping its proportions and at most
  its real size, with corners of 12 and a soft shadow. The window's icon
  (48 logical px, see "Window switching") sits over the picture's bottom
  center, and its title under that (in a small rounded box while the
  window is under the pointer or chosen). The focused window is selected
  (the focus ring, following the corners; the window under the pointer
  has a light rounded outline). Clicking a window activates it and hides
  the overview. Its close button, a round button with the close symbol
  centered on the picture's top right corner (shown on the picture under
  the pointer and on the selected one), closes the window, as its close
  button would. Dragging a window onto a workspace thumbnail moves it
  to that workspace.

**Keyboard.** *GNOME does not document this; Helix's choice:* Tab and
Shift+Tab move the keyboard between three parts, passing empty ones: the
windows, the workspace thumbnails and the dash; the chosen item of each
has the focus ring.

- Windows: the arrow keys move to the nearest window picture that way
  (on screen, not in list order); Enter activates it; Delete or Ctrl+W
  closes it (the choice moves to another window); Ctrl+Alt+← / → or
  Shift+Page Up / Page Down move it to the previous or next workspace.
  On the accessibility bus each picture also has a "Move to Workspace N"
  action per other workspace (`contracts/dbus/org.a11y.atspi.md`).
- Workspace thumbnails: ← / → (↑ / ↓) move between them, Enter or Space
  switches to the chosen one.
- Dash: ← / → move between the icons, Enter or Space acts as a click.
- Escape closes the overview; typing starts a search in the launcher.

**Hot corner.** While `org.gnome.desktop.interface` `enable-hot-corners`
is true, pushing the pointer into the top-left corner of the primary
monitor shows the overview, or hides it when it (or the launcher) is
shown. With a mouse, touchpad, mouse keys or remote relative motion, the
pointer must be on the corner pixel and keep moving up or left past it:
the unaccelerated motion beyond the corner (not the way there) is added
up, starting over when more than a second passes between pushes or the
pointer leaves the corner pixel, and the overview toggles when it reaches
100 pixels. Pointers that cannot push past the screen edge (tablet pens,
remote absolute motion, the host pointer of a nested session) toggle it
on reaching the corner pixel. The corner works again once the pointer has
left the 32×32 pixel square at the corner. It does nothing while a pointer button
is held, while the session is locked, while a fullscreen window is on the
primary monitor, while the screenshot UI is shown, or when another monitor lies to the left of or above the
corner (it is then no screen corner).

The launcher (the Apps button, `toggle-application-view`,
`org.gnome.Shell` `ShowApplications`, `FocusSearch` and `FocusApp`) and the
overview each replace the other. `OverviewActive` is true while either is
shown.

## Favorites and app folders (Helix)

**Favorites** are `org.gnome.shell` `favorite-apps` (desktop file ids, in
order; ids of apps not installed, or hidden from menus, are skipped).
The shell reads which apps are installed on a worker when it starts, and
again a few seconds after a reading is used; its UI never waits for that
reading. Until the first one is done (at login, on a busy spinning disk,
this can take many seconds), the favorites are shown as listed, windows
are matched to apps by their app id alone, and app names are their ids;
the dock, dash and switcher follow as soon as it is done (*Helix's
choice*; helixdesktop/desktop#309).

- **Dash.** The overview shows, centered at the bottom of the primary
  monitor, the favorites' icons, then (after a gap) the icons of other
  apps that have windows, most recently used first. Its icons look and
  answer as the dock's (below; *GNOME does not document this; Helix's
  choice*): one mark per window under each running app (at most four, in
  the dock's `running-indicator-style`), the focused window's app with
  its marks joined into one accent pill; the "Item feedback" highlight
  and size on hover, keyboard selection and press; and, once the pointer
  has rested on an icon as long as on the dock's (or for the keyboard's
  choice), the app's name above it with its windows' titles below
  (dimmer), as the dock's tooltip. Clicking an icon activates the app's
  most recently used window and hides the overview at once, or launches
  the app when it has none; a launch with animations sends out the launch
  copy and hides the overview after it (0.25 seconds), as the app grid
  does. Dragging an icon (past `drag-threshold`) along the dash
  moves it among the favorites (a running app dropped there becomes a
  favorite at that place; it goes before the favorite it is dropped left
  of); dropping a favorite more than 60 pixels above the dash unpins it.
- **Switching to apps.** `org.gnome.shell.keybindings
  switch-to-application-1` … `-9` (default Super+1 … Super+9) act on the
  first to ninth app of the dash (favorites, then other running apps), as
  a click on the dock does with `cycle-windows`: the app's newest window
  is activated, the next of its windows when one of them has focus, and an
  app without windows is launched.
  `open-new-window-application-1` … `-9` (default Super+Ctrl+1 … 9)
  launch the Nth app again (a new window). While the dock is on with
  Dash to Dock's `hot-keys` (below), its keys are used instead of these
  two sets.
- **Launcher.** Typing a search lists matching windows, apps and search
  results in a rounded box under the search field, in sections each
  under a small heading: "Open Windows", "Apps", then each search
  provider (its app's icon and name; see
  `contracts/dbus/org.gnome.Shell.SearchProvider2.md`). Every row starts
  with a 32 logical px icon: an app's icon, a window's icon (see "Window
  switching") with a small window sign on its corner, a result's icon;
  rows are 48 px tall (both grow with the text scale). The box shows as
  many items (headings and rows) as fit above the screen's bottom.
  *GNOME does not document this; Helix's choice:* when the results do not
  all fit, the edge row on a side with more results fades out into the box
  (not in high contrast, and not over a lit row, so the selection's ring
  stays whole), and a footer under the rows, after a separator, says how
  many more there are with a chevron pointing that way: "N more results"
  while any are below, "N results above" at the end. The pointer wheel
  scrolls the list one item per notch and a touchpad one item per row
  height of travel, never past either end; a click on the footer scrolls a
  page down (the last item shown becomes the first), or back to the top at
  the end. Scrolling lets go of a press and lights the row now under the
  pointer. The keyboard's selection is not moved by scrolling; when it
  moves, the list scrolls as little as brings it (with its heading, when
  that is just above it) into sight, and a new query starts at the top.
  The row under the pointer is lit with Hovered
  (Pressed while held) apart from the keyboard's selection, which is lit
  the same way with the focus ring inside it (`components/README.md`,
  "Shell look") and does not move with the pointer (Enter still opens
  the selected row); the light goes when the pointer leaves the row or
  the launcher, and a click opens the row on release over it. With an empty search it
  shows the app grid (below). Ctrl+D
  adds the selected app of a search to the end of the favorites, or
  removes it.

### App grid

The launcher with an empty search shows, below its search field, pages of
icons with their names: the installed apps that are neither favorites nor
in an app folder, and the app folders (a folder's icon shows its first
four apps). A page has as many columns as fit (3 to 8, at 120 pixels
each) and rows (2 to 5, at 118 pixels each); then the cells grow into the
room the page has, up to 240 × 190 pixels (both grow with the text
scale), and each icon takes the largest of 96, 80 and 64 pixels that
leaves 12 pixels at its sides and room for two lines of its name below
it (a folder's mini icons grow with it). So at 1920 × 1080 the grid spans
nearly the whole width with 96-pixel icons, and 1280 × 720 keeps 64-pixel
icons in four rows. Names take up to two lines, centred, the second
ellipsized; the item under the pointer or selected shows its whole name
(as many lines as its cell holds). Round pills below the grid show the
pages, the current one wider and white.

An app whose icon cannot be found (its desktop file names no icon, or
the icon theme does not have it) shows the icon theme's
`application-x-executable` (else `application-x-executable-symbolic`,
light grey), here and wherever the shell shows apps: the dock, the
overview's dash, the window switcher and the lock screen's notification
summary. Until an icon has been decoded, nothing is drawn in its place.

- **Order.** *GNOME does not document this; Helix's choice* (GNOME Shell
  keeps whatever `app-picker-layout` holds and appends new apps at the
  end; Helix does not copy that):
  - *Alphabetical* (the default, while `org.helixdesktop.shell
    app-grid-custom-order` is off or missing): the items sort by their
    shown names, apps and folders (by the folder's name) together,
    case-insensitive and in the locale's collation order
    (`g_utf8_collate_key`); where the locale collates by code point (C,
    POSIX) accents are set aside first, so "Éditeur" still sorts between
    "Document" and "Files". Ties go by the accents, the case, then the
    item id. `app-picker-layout` is neither read nor written, so a layout
    GNOME Shell left behind has no effect.
  - *Custom* (once the user rearranges in Helix): dropping a dragged
    icon anywhere (to a new place, into or out of a folder, or making a
    folder) turns `app-grid-custom-order` on and writes the layout.
    `org.gnome.shell app-picker-layout` (`aa{sv}`: one dictionary per
    page, item id → `{'position': <i>}`; an item id is an app's desktop
    file id or a folder's id) then gives the items' pages and order;
    items it no longer has are left out. An item it does not list goes
    before the first item of the layout (pages in order) whose name
    sorts after its own, on that item's page; after them all, at the end
    of the last page. The layout is written back (each page's items with
    positions 0, 1, …) whenever the user rearranges something.
  - In both, a page holding more than fits spills into the next, the
    folders of `org.gnome.desktop.app-folders` apply, and the apps in a
    folder sort by name as above.
  - **Sort Alphabetically.** A right click on the grid's background (on
    the launcher but not on an icon, the "Recent" heading or the search
    field, and with no folder open), or the Menu key (Shift+F10) with
    nothing selected, opens a menu with "Sort Alphabetically". It turns
    `app-grid-custom-order` off and resets `app-picker-layout`; the grid
    is sorted at once and the launcher stays open. While the grid is
    already alphabetical the entry is shown dimmed.
- **Pages.** Scrolling, Page Up / Page Down or clicking a dot shows
  another page. A dragged icon held beyond the grid's left or right side
  turns the page that way after 0.7 seconds, and again every 0.9 seconds
  while it stays there.
- **Keys.** The arrow keys move the selection (Left / Right go on to the
  previous or next page at its ends), Return opens the selected item;
  typing starts a search.
- **Opening.** Clicking (or Return on) an app launches it and closes the
  launcher; a folder opens as a box over the dimmed grid, titled with its
  name, holding its apps (up to six a row). Clicking the title asks for
  a new name ("Rename Folder"), stored as the folder's `name` (with
  `translate` false). Escape or a click outside the box closes it. A
  folder with more apps than the box's rows fit shows them in pages,
  with dots at the box's bottom; scrolling, Page Up / Page Down or a dot
  turns them.
- **Dragging** an icon (past `drag-threshold`):
  - dropped beside another icon (or on its label), it moves before or
    after it; dropped on an empty part of the page, it goes to the end
    of the page; dropped on a page dot, to the end of that page (or held
    at the side, see "Pages");
  - an app dropped on the middle of another app's icon makes a folder of
    the two at that app's place, named after a category both apps'
    desktop files list (other than GTK, GNOME, Qt and KDE), else
    "Unnamed Folder" (id: its name's letters and digits, made unique);
  - an app dropped on a folder goes into it (`apps`, and out of
    `excluded-apps`);
  - an app dragged out of an open folder's box leaves the folder (out of
    `apps`, and into `excluded-apps` when one of its categories is among
    the folder's `categories`) and is then dropped as above; a folder
    left without apps is removed (out of `folder-children`, its keys
    reset).

- **Right click** on an app opens a menu like the dock's (see "Dock",
  "Right click"): its windows (each activates it) when it runs, "Open"
  (no windows) or "New Window", the desktop file's actions, then "Pin to
  Dash" or "Unpin" (adds it to or removes it from `favorite-apps`; a
  pinned app leaves the grid for the dock), "App Details" (when
  `gnome-software` is installed), and for a running app "Quit" or "Quit
  <n> Windows". The menu opens at the pointer; the launcher stays open
  under it. Folders have no menu. The Menu key (or Shift+F10) opens the
  selected app's menu.
- **Feedback** on the icons as in "Item feedback" below. When an app is
  launched with animations on, the launcher stays shown for the launch
  animation (0.25 seconds) and then closes.

#### Recent row (Helix)

GNOME's app grid has no such row; it is a deliberate Helix addition.
*GNOME does not document this; Helix's choice:*

- **What it shows.** The first page starts with a row headed "Recent"
  (a small bold caption, dim; white in high contrast) holding the apps
  launched last from the shell, the latest first: from
  `$XDG_DATA_HOME/helix/recent-apps` (see
  `contracts/gsettings/org.gnome.desktop.privacy.md`, "App usage"), the
  apps the launcher still lists (installed and not hidden; favorites and
  apps in folders included), each once, as many as the page has columns.
  A faint line separates it from the grid below. Folders never appear in
  it, and its apps keep their own places in the grid (or folder) as well.
- **When it shows.** Only on the first page, while
  `org.helixdesktop.shell app-grid-recent` and
  `org.gnome.desktop.privacy remember-app-usage` are both on and at least
  one recent app is still listed. Not while searching (the grid is not
  shown then) and not in an open folder's box (the page under the box,
  dimmed, keeps its layout). Changes to either key apply at once, also
  while the launcher is open.
- **Pages.** While the row shows, the first page's grid holds one row
  fewer (at least one); what does not fit moves on to the next pages,
  so every item is still on exactly one page. The page dots stay at the
  same height on every page. When the row goes away the grid is laid
  out again (in a custom order, from `app-picker-layout`). A layout
  saved while the row showed (after a rearrangement) is saved as shown.
- **Using it.** Its apps work as grid apps: hover, press and launch
  feedback and the focus ring of their own (the same app's grid cell is
  not lit with it), clicking or Return launches, right click, the Menu
  key or Shift+F10 opens the app's menu, which ends with "Clear Recent
  Apps"; right click on the heading opens a menu with that entry alone.
  Clearing deletes the recent apps record (the search's launch counts
  stay) and the row goes until the next launch.
- **Keys.** The selection counts the row's apps first, then the grid's
  items. Right from the row's last app goes on to the grid's first item
  (and Left back); Down from the row goes to the grid's first line in
  the same column (its last item when that line is shorter); Up from the
  grid's first line goes to the row in the same column (its last app
  when the row is shorter); Up in the row stays. Tab moves from the
  search field to the row's first app, to the grid's first item and back
  to the search field; Shift+Tab goes the other way.
- **Dragging.** The row's apps cannot be dragged (moving the pointer past
  `drag-threshold` while pressing lets the press go; nothing launches),
  and nothing can be dropped onto the row: a drop there is no drop.
- **Accessibility.** A group named "Recent Apps" before the
  "Applications" group (`contracts/dbus/org.a11y.atspi.md`).

How GNOME's app grid looks, how many items its pages hold, how it
names new folders and how long it waits before turning a page while
dragging are not documented here; Helix's choices are above.

### Item feedback (Helix)

The app grid's icons, the dock's items and the overview's dash icons
answer the pointer and the keyboard alike, so a click feels like it
landed:

- **Hover and keyboard selection** light a rounded highlight behind the
  item, and the icon grows to 108 % of its size, centered.
- **Pressing** (a button held on the item) darkens the highlight and
  shrinks the icon to 92 %, until the button is released or the pointer
  leaves the item.
- **Clicking** (releasing on the item) that launches or activates an
  app sends a copy of its icon outwards: it grows to 180 % while fading
  out.

With `org.gnome.desktop.interface enable-animations` true these changes
move: the highlight fades in over 0.12 seconds and out over 0.2, the
icon eases to its hovered or pressed size over 0.12 seconds (ease-out)
and springs back from pressed with a slight overshoot over 0.3 seconds,
and the launch copy takes 0.25 seconds. With it false, hover and press
show at once at their final look and there is no launch copy. Nothing
moves while an item is being dragged.

The launch copy does not wait for the app. What does is the busy
pointer while the launched app starts ("Launch feedback"), and the
starting mark on the dock's and the dash's item ("Dock", "Starting
apps"), which works without a pointer (touch) and over app windows that
set their own cursor.

The feedback keeps up with the pointer: pointer motion is taken a
pointer frame at a time (one drawing per frame however many motions it
holds), and a change of hover, press or a fade's step redraws only the
app grid's cells whose look changed (on the rest of the frame as last
drawn), telling the compositor only those parts changed; the whole
launcher is drawn again only when something else changed (a page, the
search, an icon arriving, a folder opening, a drag). Likewise in the
overview, a change of the dash's feedback or tooltip redraws only the
dash (on the rest of the overview as last drawn) and tells the
compositor only its strip changed.

With `org.gnome.desktop.a11y.interface reduced-motion` `reduce` (and
animations on), only fades play: the highlight fades in and out as
above, but icons keep their size (no growing on hover, no shrinking on
press, no spring), and a launch flashes the item's highlight, which then
fades out over 0.2 seconds, instead of sending a growing copy. In the
dock, with it, the dock appears and goes away at once instead of
sliding, and urgent apps do not wiggle (`dance-urgent-applications`);
they keep their urgent mark. The setting is followed when it changes
(the app grid reads it each time it opens).

## Dock (Helix)

Besides the overview's dash, Helix shows a dock on the desktop, like
Ubuntu's Dash to Dock. It follows that extension's settings,
`org.gnome.shell.extensions.dash-to-dock` (key table in
`contracts/gsettings/org.gnome.shell.extensions.dash-to-dock.md`), when
the schema is installed, so Ubuntu's Settings controls it; without the
schema it uses the defaults below. It is off while `org.gnome.shell
disabled-extensions` lists `ubuntu-dock@ubuntu.com` or
`dash-to-dock@micxgx.gmail.com`, and it is not shown on the lock screen,
in the overview (which has its dash) or the launcher.

- **Where.** With `multi-monitor`, on every monitor (each its own dock,
  shown and hidden on its own); otherwise on one monitor: with
  `preferred-monitor` -2 (the default) the one whose connector is
  `preferred-monitor-by-connector`, else the primary monitor (`primary`,
  the default); with -1 the primary monitor; with 0 or more that monitor
  in the order the compositor lists them (the primary monitor when there
  is no such monitor). On the edge `dock-position` names (`BOTTOM` by default;
  `TOP` is below the panel). Centered on the edge, or along all of it with
  `extend-height` (then the icons start at the edge's beginning unless
  `always-center-icons`). Otherwise it is at most `height-fraction`
  (default 0.9) of the edge's length less twice the panel's height.
- **What.** In order: the Show Apps button when `show-apps-at-top`; the
  favorites (`show-favorites`); apps with windows that are not favorites,
  in the order their first window opened (`show-running`; with
  `isolate-workspaces`, only windows of the current workspace count; with
  `isolate-monitors`, only windows whose middle is on the dock's monitor,
  which also goes for the running marks and clicks);
  mounted drives that can be unmounted or ejected (`show-mounts`:
  removable drives, discs, phones; network shares only with
  `show-mounts-network`), and without `show-mounts-only-mounted` also
  drives that are not mounted but can be (clicking one, or its menu's
  "Mount", mounts it, and it then opens); extensions' dock items
  (`contracts/extensions/README.md`, "Dock items"); the Trash
  (`show-trash`, its icon full or empty); the Show Apps button
  (`show-show-apps-button`) unless at the top. A thin line separates
  these groups.
- **Looks.** Icons are `dash-max-icon-size` (default 48) pixels, made
  smaller (to 16) when they do not fit the edge, unless
  `icon-size-fixed`. The bar is dark, with opacity `background-opacity`
  for `transparency-mode` `FIXED`, 0.8 for `DEFAULT`, and for `DYNAMIC`
  `background-opacity` or opaque while a window touches the dock. Under
  (or beside) each running app, one mark per window (at most four):
  `running-indicator-style` `DOTS` / `DEFAULT` dots, `SQUARES` / `BINARY`
  squares, `DASHES` / `SEGMENTED` dashes, `SOLID` / `METRO` one bar; the
  other styles are dots. With
  `show-icons-notifications-counter`, an app with notifications in the
  list has a red badge with their number (9+ above nine). Pointing at an
  item shows its name (the app's, the drive's, "Trash", "Show Apps")
  beside the bar; for an app with windows, below its name (dimmer) the
  windows' titles, as many as the dock counts for it (newest used first,
  at most five, then "N more"; "Untitled" for a window without one).
  With `hide-tooltip` nothing is shown on pointing.
- **States.** *GNOME does not document this; Helix's choice:* three
  states are told apart by shape as well as color. The item under the
  pointer has a light square behind its icon (stronger while pressed;
  a white outline in high contrast) and only it. The focused window's
  app has its running marks joined into one wide pill (at least 18 px)
  in the accent, whatever the indicator style. An app wanting attention
  has an orange dot at its icon's top left corner (and wiggles, below).
  The item with keyboard focus has the focus ring.
- **Tooltips.** *GNOME does not document this; Helix's choice:* an
  item's name shows once the pointer has rested on it for 300 ms; moving
  on to another item while one is shown, or within half a second of it
  going, shows the next at once.
- **Showing and hiding.** With `dock-fixed` the dock is always shown and
  keeps its room (windows are not placed under it). Otherwise it is above
  windows, and with `intellihide` it hides while a window of the current
  workspace overlaps it, which windows counting by `intellihide-mode`:
  `ALL_WINDOWS`, `FOCUS_APPLICATION_WINDOWS` (the focused app's, the
  default), `MAXIMIZED_WINDOWS` (those spanning the monitor along the
  dock's edge) or `ALWAYS_ON_TOP` (none). With `autohide` and without
  `intellihide` it is hidden unless the pointer is on it. A hidden dock
  with `autohide` shows again when the pointer reaches the screen edge
  (after `show-delay` seconds) and hides `hide-delay` seconds after the
  pointer leaves it. While the focused window covers the whole monitor (full
  screen) the dock is hidden, and shows at the edge only with
  `autohide-in-fullscreen`. The edge is a strip four logical pixels
  deep along the screen edge, so the pointer need not reach the last
  pixel (while the dock is hidden the strip takes pointer input there).
  *Helix's choice (desktop#319):* a dock shown from the edge keeps the
  strip while it is shown, and the pointer on the strip counts as on the
  dock: a pointer resting at the edge beside the dock keeps it shown, and
  it hides `hide-delay` seconds after the pointer has left both the strip
  and the dock (coming back to either first keeps it). While the bar is
  up the strip leaves the bar's span along the edge to it, so it never
  takes the bar's input.
  With `require-pressure-to-show` (the default) the pointer's
  unaccelerated motion towards the edge while on the strip
  (`zwp_relative_pointer_v1`, which is not stopped by the edge) is added
  up, starting over when more than a second passes between pushes or the
  pointer leaves the strip, and the dock shows at once when it reaches
  `pressure-threshold` pixels. A pointer resting on the strip also shows
  it, after half a second or `show-delay` seconds, whichever is longer
  (Helix's own choice: a slow approach should not need a shove). Without
  `require-pressure-to-show` the dock shows after `show-delay` seconds on
  the strip. Showing and hiding, the bar
  slides in from beyond its edge and back out over `animation-time`
  seconds (default 0.2, eased out; at most 2); a dock asked to show
  while sliding out turns back from where it is. It appears and goes at
  once when `org.gnome.desktop.interface enable-animations` is off, and
  when it is taken down for the overview, the launcher or the lock
  screen.
- **Clicking an app.** `click-action` (left button) and
  `middle-click-action` decide (`shift-click-action` is not used: the
  shell does not see modifiers on dock clicks): `cycle-windows` activates
  the app's newest window, or when one of its windows has focus the next
  of its windows (by the order they opened); `minimize` minimizes the
  app's windows when one has focus, else activates; `launch` starts it
  again; `minimize-or-overview` minimizes when focused, opens the
  overview when it has several windows, else activates;
  `focus-or-appspread` likewise without minimizing; `previews`,
  `focus-or-previews`, `minimize-or-previews` and
  `focus-minimize-or-previews` show its windows when it has several:
  with `show-windows-preview` (the default) as previews (below), else as
  a menu of their titles; `focus-minimize-or-appspread`
  minimizes when focused, else opens the overview or activates; `quit`
  closes its windows; `skip` does nothing. An app without windows is
  launched (except with `skip`). A drive opens in the file manager, the
  Trash opens, Show Apps opens or closes the launcher.
- **Scrolling** over the dock, by `scroll-action`: `cycle-windows`
  activates the next (or previous) window of the app under the pointer;
  `switch-workspace` switches to the workspace to the right (or left).
  With `scroll-switch-workspace` (the default), scrolling that
  `scroll-action` leaves unused (`do-nothing`, or `cycle-windows` away
  from an app) switches workspaces too.
- **Activating an app** (a click with `cycle-windows` and the like, or a
  hot key) on an app without focus brings up only its newest used window
  with `activate-single-window` (the default); without it, all its
  windows come up, the newest used on top.
- **Window previews** are a popup beside the app's icon (above a bottom
  dock): a tile per window, at most four in a row, each 220 pixels wide
  with the window's picture (taken when the popup opens, its outline until
  the picture comes), its title below and a close button at the top
  right. Clicking a tile activates the window; the close button closes
  it; Escape or a click outside closes the popup; the arrow keys move
  between tiles and close buttons, Return chooses.
- **Right click** opens a menu. For an app: with `show-windows-preview`
  and windows open, "All Windows" (shows the previews), else its windows
  by title (each activates it); then "Open" (no windows) or "New Window", the desktop
  file's actions (`Actions=`), the app's quicklist entries
  (`contracts/dbus/com.canonical.Unity.LauncherEntry.md`, "Quicklists";
  a submenu entry, marked with an arrow, shows its entries in place of the
  menu, under a "Back" entry; Right opens it from the keyboard, Left
  goes back),
  then "Pin to Dash" or "Unpin" (adds it to
  or removes it from `favorite-apps`), "App Details" (GNOME Software's
  page for it, when `gnome-software` is installed), and for a running app
  "Quit" or "Quit <n> Windows" (closes its windows). For a drive: "Open",
  "Eject" (or "Unmount"). For the Trash: "Open" and, when it holds
  anything, "Empty Trash", which asks first ("Empty Trash?", "All items in
  the Trash will be permanently deleted.", "Cancel" / "Empty Trash") and
  then empties the trash of every mount (as `gio trash --empty` does).
- **Feedback** on the items as in "Item feedback" (App grid section).
- **Starting apps** (helixdesktop/desktop#298). While an app the shell
  launched is starting ("Launch feedback", "Starting apps on the dock"),
  its item's icon is dimmed. With `enable-animations` on and without
  `reduced-motion` `reduce`, it breathes: its opacity goes smoothly from
  85 % down to 45 % and back every 1.6 seconds (redrawn 20 times a
  second). Without animations or with reduced motion it stays at 50 %.
  Nothing moves or bounces, and the layout does not change while it
  starts. The item's accessible object is busy and its description says
  "starting". When the launch ends the icon is drawn as before. *Helix's
  choice:* an app that is not pinned gets an item of its own among the
  running apps while it starts (as GNOME's dash shows starting apps),
  where it would appear once running; if the launch ends without a
  window, the item goes again. The overview's dash shows the same starting
  apps (pinned or not) dimmed at 50 %, without breathing. The app grid
  does not: it closes when it launches an app.
- **Dragging** an app's icon along the dock moves it among the favorites
  (a running app dropped there becomes a favorite at that place);
  dropping a favorite more than 60 pixels away from the dock unpins it.
- Apps' counts, progress and urgency from
  `com.canonical.Unity.LauncherEntry` show on their icons
  (`contracts/dbus/com.canonical.Unity.LauncherEntry.md`); an app's count
  replaces its notification count. Urgent apps get an orange dot.
  When an app turns urgent, the dock shows for 2 seconds
  (`show-dock-urgent-notify`, the default) and its icon wiggles along
  the bar for 1.6 seconds (`dance-urgent-applications`, the default; not
  with animations off). An app is urgent when its LauncherEntry says so
  or one of its windows wants attention (see "Windows wanting
  attention"); with `workspace-agnostic-urgent-windows` (the default),
  such windows count on every workspace, also with `isolate-workspaces`
  (the app shows, and clicking it reaches that window).
- With `isolate-locations` (the default) a file manager window showing a
  drive or the Trash belongs to that drive's or the Trash's item, not to
  the file manager. That item gets the window's running dot and the
  focused-app pill, and a click on it brings the window up (the most
  recently used one when there are several) instead of opening a new
  one. The file manager is the app that opens folders (the default app
  for `inode/directory`). Helix knows what a window shows only by its
  title (the file manager's D-Bus window paths would need GTK's private,
  undocumented `gtk_shell1` protocol): the drive whose name it is, else the Trash when it is the Trash's
  display name (`trash:///`'s `standard::display-name`) or "Trash". So a
  folder named like a drive is taken for it. Without
  `isolate-locations` all of the file manager's windows are its own.
- **Keyboard.** `switch-panels` reaches the dock after the panel (see
  "Window switching"); a hidden dock shows while it has the keyboard. The
  first item (the last with `switch-panels-backward`) gets the focus
  ring. Left and Right (Up and Down on a side edge) move along the
  items, Home and End to the ends; Enter or Space acts as a click (with
  `click-action`) and gives the keyboard back; Shift+F10 or the Menu key
  opens the item's menu with its first entry selected (the menu is
  operated as any menu; closing it returns to the dock); Escape gives the
  keyboard back to the window that had it, and the dock hides again as
  its settings say. The focused item is the focused object on the
  accessibility bus.
- **Keys.** With `hot-keys` (the default) and the dock on,
  `app-hotkey-1` … `-10` (Super+1 … Super+0) act on the first to tenth
  app of the dock (favorites, then running apps; on the first monitor's
  dock) as a click does (`click-action`), `app-shift-hotkey-N` as a
  Shift+click (`shift-click-action`) and `app-ctrl-hotkey-N` launch the
  app again (a new window). After one of them, or `shortcut` (Super+Q),
  for `shortcut-timeout` seconds (default 2) the apps' icons show their
  numbers (1 … 9, then 0) at their top left (`hotkeys-overlay`) and the
  dock is shown (`hotkeys-show-dock`; it hides again afterwards unless
  the pointer is on it). `shortcut-text` is not used.
- The remaining keys are not used.

**App folders** are `org.gnome.desktop.app-folders` `folder-children`; each
child `<id>` is a `org.gnome.desktop.app-folders.folder` at
`/org/gnome/desktop/app-folders/folders/<id>/`:

- its name is `name`, or with `translate` true the `Name` of the desktop
  directory entry `name` (in `desktop-directories/` under the XDG data
  directories), else `name` as it is;
- an app is in it when its id is in `apps`, or one of its desktop file's
  `Categories` is in `categories`, unless its id is in `excluded-apps`;
- folders with no installed app are left out.

A folder's row (tagged "Folder") opens it: the launcher then lists the
folder's apps, its name in the search field's place. Backspace with an
empty search, or Escape, goes back; typing searches all apps.

## Panel layout (Helix)

The top panel has three zones: left, center and right. Which items each
zone shows, and in which order (left to right), are `org.helixdesktop.shell`
`panel-left`, `panel-center` and `panel-right`
(`contracts/gsettings/org.helixdesktop.shell.md`). The built-in items are:

| Id | Item | Shown | A click |
|----|------|-------|---------|
| `helix:apps` | the workspace indicator: one round dot per workspace (at most 12), the active one a wide pill (`contracts/gsettings/workspaces.md`); named "Apps" on the accessibility bus | always | opens or closes the app launcher |
| `helix:workspaces` | the same indicator | with more than one workspace, and only when `helix:apps` is not in the panel | opens or closes the app launcher |
| `helix:clock` | the date and time in bold, with a dot while there are unseen notifications | always | opens or closes the notification list |
| `helix:tray` | apps' status icons (`contracts/dbus/org.kde.StatusNotifierItem.md`) | while an item is shown | see that file |
| `helix:accessibility` | the accessibility indicator ("Accessibility menu") | see "Accessibility menu" | opens its menu |
| `helix:keyboard` | the input source indicator (`contracts/gsettings/input-settings.md`) | with two or more input sources | opens its menu |
| `helix:status` | the system status icons ("System status") | only when `helix:power` is not in the panel (it shows them) | opens quick settings |
| `helix:power` | the system pill: the status icons, then a power icon (`system-shutdown-symbolic`); one button "System" on the accessibility bus | always | opens or closes quick settings |

Default: `helix:apps` and `helix:workspaces` on the left, `helix:clock`
in the center, then `helix:tray`, `helix:accessibility`,
`helix:keyboard`, `helix:status` and `helix:power` on the right.

- **Pills.** *GNOME does not document this; Helix's choice of
  measures:* every item that reacts to clicks (all built-in items but
  the status icons, which have their own, and the privacy indicators)
  is a pill as tall as the panel less 4 px above and below: clear at
  rest, a light fill (white at 15 %) under the pointer, a stronger one
  (25 %) while pressed or while what it opens is open (the launcher,
  the notification list, quick settings, the input source menu, the
  accessibility menu); a white outline in high
  contrast (2 px for pressed or open). Keyboard focus is the focus ring
  around the pill. A click acts when the button is let go over the item
  it was pressed on; moving off while pressed cancels it.
- **Placing.** Left items are placed from the panel's left end, right
  items from its right end, in their order, 4 pixels apart. Center items
  are centered on the panel, but moved right of the left items or left
  of the right items when they would overlap them. A center item that
  still does not fit is left out.
- **Extensions.** `<extension id>/<item id>` is an enabled extension's
  panel item (`contracts/extensions/README.md`); it is shown in a zone
  its manifest allows (else not at all). The editor lists them by their
  manifest names, and its Hidden list offers those not shown (added at
  the end of the first zone they suit).
- **Ids.** An id Helix does not know (another Helix version's, or an
  extension that is not enabled) is kept in the key but not shown. An id
  in more than one place is shown at its first place (left, center,
  right, in order). An item in no zone is not shown, except
  `helix:power`: without it, there would be no way to reach quick
  settings with the pointer. When it is in no zone, it is shown at the
  right end.
- **Privacy indicators.** Sharing (the screen is shared) and recording
  (a screen recording is running) are not layout items and cannot be
  removed. They are shown left of the right zone's items, sharing first,
  4 px apart, each a pill as tall as the other pills in red (`#C01C28`;
  white on it is 6.1:1) with white content: sharing the
  `screen-shared-symbolic` icon alone (8 px each side), recording the
  `media-record-symbolic` icon and how long the recording has run
  ("0:42", "12:05", "1:02:03", updated every second). The recording pill
  is a button: darker under the pointer (`#A51D2D`) and while pressed
  (`#8B1622`), and a click (on release) stops the recording; sharing does
  nothing on a click. In high contrast both pills have a white outline.
  On the accessibility bus sharing is a label "Sharing", recording a
  button "Stop recording" described by the time.
  *GNOME does not document its indicators' look; Helix's choice.*
  Microphone, camera and location stay status icons in the status area.
- **On-screen display.** On-screen displays (`ShowOSD`) float above
  windows near the bottom of the monitor (`contracts/dbus/org.gnome.Shell.md`);
  they never cover the panel or the clock.
- **Keyboard.** `switch-panels` moves keyboard focus to the panel's
  items that react to clicks, left to right. Each status icon in
  `helix:tray` is one control. Enter or Space acts as a click.
- **Popups.** The input source and accessibility menus, and status
  icon menus, open below their item. Quick settings open at the panel's
  right end and the notification list at its center, wherever their
  items are.
- **Changes** to the keys apply at once.

**Editing.** A right click on the panel, outside a status icon (which
has its own menu), opens a menu with "Customize Panel…". It opens a
dialog with one column per zone (Left, Center, Right) and a fourth for
the quick settings switches ("Quick Settings").

- **Rows.** Each column lists its items by name, in order. Ids Helix
  does not know are not listed, and keep their places when others move.
  Each row has buttons to move the item up or down, to the neighboring
  zone (left or right; zone columns only), and to remove it.
  `helix:power` has no remove button.
- **Hidden.** Below the columns, under "Hidden": the panel items in no
  zone (under Right) and the switches not shown (under Quick Settings).
  Each has an add button, which adds it at the end of the right zone,
  or at the end of the switches.
- **Reset** restores the defaults; **Done** or Escape closes the dialog.
- Each change is written to the keys at once, and the panel follows.
  The dialog's top edge stays where it is while rows come and go.
- **Keyboard.** Tab and Shift+Tab (or the arrow keys) move between the
  buttons in reading order, and Enter or Space presses one.
- Without the `org.helixdesktop.shell` schema installed, the dialog says that
  changes cannot be saved.
- The dialog leaves the panel uncovered.
- **Dragging** (while the dialog is open): a panel item can be dragged
  along the panel. Pressing on it and moving at least 8 pixels picks it
  up; an accent line shows where it would go (between two items of the
  zone under the pointer, or at a zone's end; a zone an extension's item
  does not allow shows no line). Releasing there moves it. Releasing
  below the panel removes it (not `helix:power`). Escape cancels a
  drag.

## Accessibility menu (Helix)

While `org.gnome.desktop.a11y always-show-universal-access-status` is
true, or any of its switches is on, the panel shows an accessibility
indicator (a figure with arms out; `helix:accessibility`, see "Panel
layout"; by default left of the input source indicator).
Clicking it opens a menu below it with a check box per switch, in this
order (a switch whose key is not installed is left out):

| Switch | Setting |
|--------|---------|
| High Contrast | `org.gnome.desktop.a11y.interface high-contrast` |
| Zoom | `org.gnome.desktop.a11y.applications screen-magnifier-enabled` |
| Large Text | `org.gnome.desktop.interface text-scaling-factor`: on is 1.25, off 1.0; shown on when above 1.0 |
| Screen Reader | `org.gnome.desktop.a11y.applications screen-reader-enabled` |
| Screen Keyboard | `org.gnome.desktop.a11y.applications screen-keyboard-enabled` |
| Visual Alerts | `org.gnome.desktop.wm.preferences visual-bell` |
| Sticky Keys | `org.gnome.desktop.a11y.keyboard stickykeys-enable` |
| Slow Keys | `org.gnome.desktop.a11y.keyboard slowkeys-enable` |
| Bounce Keys | `org.gnome.desktop.a11y.keyboard bouncekeys-enable` |
| Mouse Keys | `org.gnome.desktop.a11y.keyboard mousekeys-enable` |

Choosing a switch turns it on or off and closes the menu. The menu
follows changes made elsewhere (it shows the settings as they are when
opened); the indicator comes and goes with them.

### Large Text in the shell

`org.gnome.desktop.interface text-scaling-factor` (Large Text sets 1.25)
scales the shell's own text, followed at once when it changes (from 0.5
to 3; other values are clamped):

- Every text size the shell draws is multiplied by it: the panel, menus,
  quick settings, the notification list and its calendar, banners,
  dialogs and password prompts, the launcher and app grid, the switcher,
  the dock's tooltips and the on-screen keyboard's labels.
- The boxes that hold text grow by the same factor: the panel's height
  (32 logical px at 1; its exclusive zone follows), menu widths and row
  heights, quick settings' width, rows, switches and buttons, the
  notification list's and calendar's columns and lines, banners, dialog
  widths and lines, the launcher's search field and result rows, the
  window switcher's rows, the screen sharing dialog's rows and buttons,
  the dock's tooltips, the on-screen display, and the app grid's cells.
- Icons keep their sizes.
- The lock screen keeps its own sizes for now.

Checked in renders at 1.25 and 1.5 on a 1280×720 screen: the panel,
menus, quick settings, the notification list and calendar, a banner with
buttons, the question dialogs, the dock with a tooltip, app grid cells
and the on-screen display. The launcher's results, the switcher and
prompts follow the factor but have not been rendered at it.

## Quick settings (Helix)

The panel's system pill (`helix:power`) and `org.gnome.shell.keybindings
toggle-quick-settings` (default Super+S) open or close a menu under the
panel's right end (400 logical px wide, growing with the text scale),
holding, from the top:

- **The top row**: the battery's icon and charge in percent (when UPower
  has a battery), then round buttons with symbolic icons at the row's
  end: **Take Screenshot** (closes the menu and opens the capture overlay,
  as `show-screenshot-ui`), **Settings** (closes the menu and opens
  helix-settings-app, else gnome-control-center; left out when neither is
  installed), **Lock Screen** (when locking is allowed) and **Power Off /
  Log Out**, which opens (or closes) the other power actions logind
  allows in a list just under the row: Switch User… (see
  `org.gnome.desktop.lockdown.md`, "User switching"), Suspend, Log Out…,
  Restart…, Power Off…. Screenshot and Settings are not shown on the lock
  screen. The top row stays in sight while the rest scrolls.
- **Volume**: a round flat button with the volume's icon (muted, low,
  medium, high, overamplified) that mutes or unmutes, then a slider for
  the default output's volume (0 to 100 %, or to 150 % with
  `org.gnome.desktop.sound allow-volume-above-100-percent`) and the level
  in percent; clicking the slider sets the volume where it was clicked
  (and unmutes). Without a sound server (`pactl`) the row is left out.
- **Brightness**, when a monitor's backlight can be controlled
  (DisplayConfig `Backlight`): the brightness icon and a slider setting
  every such monitor to the same fraction of its range.
- Extensions' sliders (`contracts/extensions/README.md`), in the order
  of `org.helixdesktop.shell` `quick-settings`.
- Sliders are a rounded track (6 px) filled up to the value, with a round
  knob (18 px) at the value; high contrast outlines the track and knob.
- Switches are pills (56 px tall), two to a row: an icon (in the color of
  their words; an extension's own icon), a bold title and, when there is
  one, a subtitle under it: the connected network's name for Wi-Fi, the
  connected device (or how many) for Bluetooth, the active mode for
  Power Mode, an extension's subtitle. They are Control when off and the
  accent fill when on. A switch with a list or menu has its last 32 px as
  a separate part with a chevron (pointing down while its list is open),
  2 px apart. They come in the order of
  `org.helixdesktop.shell` `quick-settings` (only those listed; extensions'
  toggles too; ids
  `helix:wifi`, `helix:bluetooth`, `helix:airplane-mode`,
  `helix:auto-rotate`, `helix:night-light`, `helix:dark-style`,
  `helix:do-not-disturb`; default: all, in this order): **Wi-Fi** (when
  NetworkManager runs), **Bluetooth** (when BlueZ has an adapter), **Airplane
  Mode** (when either is there), **Auto Rotate** (when iio-sensor-proxy
  has an accelerometer: `orientation-lock`, inverted), **Night Light**
  (`org.gnome.settings-daemon.plugins.color night-light-enabled`), **Dark
  Style** (`org.gnome.desktop.interface color-scheme` `prefer-dark`, else
  `default`) and **Do Not Disturb** (`org.gnome.desktop.notifications
  show-banners`, inverted); then, after them, **Power Mode** when
  power-profiles-daemon runs (*GNOME does not document this; Helix's
  choice:* it is on while the mode is not Balanced; clicking it switches
  between Balanced and Power Saver, or the first other mode offered). The
  Wi-Fi, Bluetooth and Power Mode switches have a "›" part that opens (or
  closes) their list under the switches; only one list is open at a
  time. Power Mode's list has one row per profile offered (Power Saver,
  Balanced, Performance) with its icon, the active one checked; choosing
  one makes it active.

Escape or a click outside closes it; choosing a power action closes it
too. The values are read when it opens and after each change.

On short screens the menu is no taller than its monitor below the
panel (8 logical px kept free at the bottom):

- The Wi-Fi or Bluetooth list shows at most six rows; more scroll inside
  it (the mouse wheel over it), with a thin bar showing where it is.
- When the whole menu still does not fit, the part under the top row
  (the power actions when open, sliders, switches, the list) scrolls with
  the wheel, with a thin bar at its right edge; the top row stays.
- Moving the keyboard focus to a control out of sight scrolls it into
  sight.

Keyboard:

- Opened from the keyboard (`toggle-quick-settings`, or Enter on the
  panel's Power or status item while the panel has the keyboard, see
  "Panel layout"), the menu takes the keyboard (its layer surface asks
  for exclusive keyboard interactivity) and its first control has the
  focus. Opened by a click it takes the keyboard on demand (when clicked);
  the first Tab or arrow then focuses the first control (Shift+Tab, Up or
  Left the last).
- The focus goes, with Tab and Shift+Tab (wrapping), through: the top
  row's buttons, the power actions (when open), the sliders (the mute
  button, Volume, Brightness, extensions' sliders), the switches row by
  row (each switch, then its "›"), the open list's rows. Up, Down,
  Left and Right move to the nearest control that way (Left and Right
  within a row).
- On a slider, Left and Right change the value by its step (5 % of its
  range), Page Down and Page Up by two steps, Home and End to its ends;
  held keys repeat.
- Space or Enter does what a click does: flips a switch, presses a
  button, chooses a row, a power mode or a power action. On a "›" it opens the list, focusing
  its first row (or closes it).
- Escape closes an open list first (its "›" taking the focus), then the
  menu. Closed, the keyboard goes back to where it was: the panel item
  the menu was opened from, else the window that had it.
- The focused control has the focus ring (2 px of the accent, as chosen
  with `accent-color`, just outside it) and is the one marked focused on the accessibility bus;
  every reachable control is focusable there.

The switches act on (all on the system bus):

- Wi-Fi: NetworkManager's `WirelessEnabled` property
  (`org.freedesktop.NetworkManager`).
- Bluetooth: `Powered` of every BlueZ adapter (`org.bluez.Adapter1`).
- Airplane Mode is on while Wi-Fi is off (or absent) and no adapter is
  powered (or there is none). Turning it on turns Wi-Fi, mobile broadband
  (`WwanEnabled`) and Bluetooth off; turning it off turns Wi-Fi and
  Bluetooth on.
- Power Mode: power-profiles-daemon's `ActiveProfile`
  (`org.freedesktop.UPower.PowerProfiles` at
  `/org/freedesktop/UPower/PowerProfiles`, else the older
  `net.hadess.PowerProfiles`), from its `Profiles`.

### Wi-Fi networks and Bluetooth devices

- **Networks** (while Wi-Fi is on): the access points of NetworkManager's
  Wi-Fi devices (`DeviceType` 2; `org.freedesktop.NetworkManager.Device.Wireless`
  `AccessPoints`), one row per network name (`Ssid`; hidden networks
  without one are left out), keeping the strongest (`Strength`), strongest
  first, at most eight. Each row shows the signal icon (as in the status
  area), the name, a lock when the network is secured (`Flags` privacy bit
  or non-zero `WpaFlags`/`RsnFlags`) and "Connected" for the device's
  `ActiveAccessPoint`.
- Choosing a network that is not connected: when a saved connection is
  for that name (`org.freedesktop.NetworkManager.Settings`
  `ListConnections`, each connection's `GetSettings` `802-11-wireless`
  `ssid`), `ActivateConnection(connection, device, access point)`; else,
  for an open network, `AddAndActivateConnection({}, device, access
  point)`; else, for a new secured network, also
  `AddAndActivateConnection({}, device, access point)`: NetworkManager
  then asks the shell's secret agent for the password
  (`contracts/dbus/org.freedesktop.NetworkManager.SecretAgent.md`).
  Choosing the connected network does nothing.
- **Devices** (while Bluetooth is on): BlueZ's paired devices
  (`org.freedesktop.DBus.ObjectManager` of `org.bluez` at `/`, objects with
  `org.bluez.Device1` `Paired` true), by `Alias`, at most eight, with
  "Connected" for connected ones. Choosing one calls `Connect()` or, when
  connected, `Disconnect()`.
- **Send Files…**, below the devices while any is paired: closes the menu
  and sends files over Bluetooth, asking for the device and the files
  (`contracts/dbus/org.bluez.obex.md`, "Sending").
- **Pair New Device…**, the last row of the device list: starts discovery
  on every powered adapter (`org.bluez.Adapter1` `StartDiscovery()`); the
  list then shows the unpaired devices found that have a name, at most
  eight, under the heading "Nearby Devices". Choosing one calls
  `Pair()` (codes go through the shell's pairing agent,
  `contracts/dbus/org.bluez.Agent1.md`), then `Trusted` true and
  `Connect()`; when pairing fails a notification "Cannot pair with
  <name>" gives the reason. Closing the list or the menu stops discovery
  (`StopDiscovery()`).
- The lists are read with the rest of the status (see "System status");
  "No Networks" or "No Devices" when empty.

## System status (Helix)

The system status item (`helix:status`, see "Panel layout"; by default left of the Power button) shows, right to left:

- **Battery**, when UPower's display device
  (`/org/freedesktop/UPower/devices/DisplayDevice`) is present: its
  `IconName`, and with `org.gnome.desktop.interface
  show-battery-percentage` its `Percentage`.
- **Volume**: `audio-volume-muted-symbolic` (muted or at 0),
  `-low-` (to 33 %), `-medium-` (to 66 %) or `-high-symbolic`, when a
  sound server answers.
- **Network**, when NetworkManager runs: for the primary connection,
  `network-wireless-signal-{none,weak,ok,good,excellent}-symbolic` (Wi-Fi,
  by the access point's strength: below 20, 40, 50, 80 and above),
  `network-wired-symbolic` (Ethernet), `network-vpn-symbolic` (VPN), or
  `network-cellular-connected-symbolic` (mobile); without one,
  `network-wireless-offline-symbolic` while Wi-Fi is on, else
  `network-offline-symbolic`; `airplane-mode-symbolic` in airplane mode.
- **Location**: `location-services-active-symbolic` while an app uses
  GeoClue (`contracts/dbus/org.freedesktop.GeoClue2.Agent.md`, "Location
  in use").
- **Microphone**: `audio-input-microphone-symbolic` while a PipeWire node
  of `media.class` `Stream/Input/Audio` is running, except streams that
  record an output rather than an input (`stream.capture.sink` true) or
  only watch levels (`stream.monitor` true).
- **Camera**: `camera-web-symbolic` while a camera is running: a PipeWire
  node of `media.class` `Video/Source` whose `media.role` is `Camera` or
  whose `device.api` is `v4l2` or `libcamera` (screen casts are not
  cameras).

Icons come from the icon theme (`org.gnome.desktop.interface
icon-theme`, then `Adwaita`, then `hicolor`), drawn in the panel's text
color. When `icon-theme` changes, every icon the shell shows (panel,
dock, app grid, notifications) is looked up again in the new theme. The status follows the services' property changes, and is read
again every 5 seconds; clicking it opens the quick settings.

## Window switching (Helix)

Keys of `org.gnome.desktop.wm.keybindings` (and `-backward` variants):

- `switch-applications` (defaults include Alt+Tab and Super+Tab) opens the
  application switcher: one entry per application (windows with the same
  app id), ordered by each application's most recently focused window. A
  window without an app id is an entry of its own. Entries show the
  application's name (from its desktop file, else the app id) and how many
  windows it has. Activating an entry activates the application's most
  recently focused window. It is a centered rounded box with a row of the
  applications' icons (each its most recent window's icon, see below), as
  large as fit the monitor: 96 logical px, shrinking to as little as 32
  (twelve applications fit at 64 px or more on a 1280 px wide monitor);
  the selected one in a light rounded square with the focus ring around
  it, one under the pointer in a fainter one; the selected application's name in bold under the row; an
  application with several windows has a small dot under its icon per
  window (at most four). When even 32 px icons do not fit, it is a list
  instead (a row per application with its icon, name and window count).
  A click on an entry activates it (on release, see `components/README.md`
  "Hover and press"); a click outside cancels.
- `switch-windows` opens the window switcher: one entry per window, most
  recently focused first.
- `switch-group` (defaults Alt+Above_Tab and Super+Above_Tab) opens the
  window switcher for the focused window's application only.
- In each switcher the entry after the current one is selected (the last
  one, backward); pressing the keys again moves the selection (backward
  with the `-backward` keys or Shift). Releasing the modifier activates
  the selected entry; Escape cancels. With nothing else to switch to, the
  keys do nothing.
- In the application switcher, Down or the key above Tab shows the
  selected application's windows (the switcher becomes a window switcher
  for that application, its most recent window selected); Up goes back
  to the applications.
- `cycle-windows` (default Alt+Escape) and `cycle-group` (Alt+F6) switch
  directly, without a switcher: each press activates the next window, of
  every application or of the focused window's application, in most
  recently used order (backward with the `-backward` keys). A cycle starts
  with that order at the first press; presses less than 1.5 seconds apart
  continue along it (as the shell does not see the modifier being let go
  without a switcher), and a pause starts a new cycle. They follow
  `current-workspace-only` of `org.gnome.shell.window-switcher`.
- `switch-panels` (Ctrl+Alt+Tab) moves keyboard focus to the panel: Left,
  Right and Tab move between its controls (the items that react to
  clicks, see "Panel layout"), Enter or Space activates one, Escape
  leaves. The key again moves the focus on to the dock (when it is on;
  see "Dock"), and from the dock back to the panel;
  `switch-panels-backward` goes the other way (from nothing: to the
  dock's last item).
- `Above_Tab` in an accelerator means the key above Tab, whatever symbol
  the layout gives it (the grave accent on a US layout).
- `current-workspace-only` of `org.gnome.shell.app-switcher` and
  `org.gnome.shell.window-switcher` limits the switchers to the active
  workspace (`contracts/gsettings/workspaces.md`); `app-icon-mode` of
  `org.gnome.shell.window-switcher` shapes the window switcher
  (`switch-windows`, `switch-group`, and an application's windows reached
  from the application switcher; not the application list itself): with
  `thumbnail-only` or `both` (the default) it is a row of tiles, at most
  eight (fewer when the monitor is narrower), each a picture of the
  window (taken when the switcher opens, as for the overview; the
  window's icon at 64 pixels until it comes) with the window's title
  below, the selected tile highlighted with the focus ring around it (a
  tile under the pointer highlighted alone); with `both` the window's icon (32
  pixels) sits on the picture's bottom right corner. With `app-icon-only`
  it is the list described above.
- Switcher entries show a window's icon: the one its app set
  (`xdg_toplevel_icon_manager_v1`: an icon theme name, or the largest
  image it gave; for X11 windows the largest square image in
  `_NET_WM_ICON`, else its largest image centered on a transparent
  square, followed as it changes), else its app's icon (the icon of the desktop file named
  by its app id, or for X11 windows its `WM_CLASS` class). Helix asks for
  24, 48 and 96 pixel images (`icon_size`).
- The application launcher lists open windows (matching the search on
  title or app id) above the apps; choosing one activates it.
- Activating raises the window, gives it focus, and brings it back if it
  was minimized.
- The compositor tells the shell about windows (app id, title, focus,
  workspace, or all workspaces) and the workspaces (how many, which is active), and
  activates windows, switches workspaces and moves windows between them on
  request, over Helix's private `helix_window_list_v1` Wayland protocol,
  offered only to the shell it launched.

## Screen capture (Helix)

The shell serves `org.gnome.Shell.Screenshot`, but the pixels are the
compositor's. The shell asks for captures over Helix's private
`helix_screenshot_v1` Wayland protocol, offered only to the shell the
compositor launched: it names the target (every monitor, an area in
layout coordinates, or the focused window), whether to draw the pointer,
and a file descriptor; the compositor writes a PNG image to it and
reports the captured rectangle, or why it failed. Captures are refused
while the session is locked. The shell can also hand the compositor a PNG
image to put on the clipboard (`image/png`); the compositor then owns the
selection and serves it to Wayland and X11 clients until something else
replaces it. Likewise (since version 6) UTF-8 text, offered as
`text/plain;charset=utf-8`, `text/plain`, `UTF8_STRING`, `STRING` and
`TEXT`. Since version 7, for Agent Access's clipboard methods
(`contracts/agent-access/README.md`, "Clipboard methods"): data of one
type an agent copies (plain text offered as above), owned by the
compositor for the agent; what the clipboard offers and who set it (a
Wayland client by a window's app id and its process, an X11 app by the
focused X11 window when it took the clipboard, the shell, an agent, a
remote desktop session), with a number that changes with every change
of the clipboard; and the content, written into a file descriptor only
while the clipboard is still the change of that number. Since version 8,
for Agent Access's *Screen and input* methods
(`contracts/agent-access/README.md`, "Screen and input methods"): a
picture of the layout, an area of it, or one window, without the pointer,
where every window not in a list the shell gives (by window list id;
windows without one too) and every layer surface whose namespace is not
in another list is drawn as opaque black in its place in the stacking
order, with how many were blacked out; and runs of synthetic input into
one window (`helix_agent_input_v1`), which the compositor carries out an
event at a time, checking just before each that the session is unlocked,
no Agent Access prompt is shown, the window has the keyboard focus, a
pointer event's point is on the window's own surface, and a key's text
field is not a password or PIN field (`zwp_text_input_v3` content
purpose); the events go to the client without the compositor's key
bindings or window management, keys of the user's layout through the
seat and text through a keymap made for it. Input from the machine's
devices, a remote desktop session, EIS or the headless test socket stops
every run at once and refuses new ones for 2 seconds. Ordinary clients
have no way to capture the screen; sandboxed apps use the Screenshot
portal.

The same protocol (since version 5) gives the shell pictures of single
windows by their window-list id, for the overview, the window switcher's
tiles and the dock's window previews. *GNOME does not document this;
Helix's choice:* the shell has at most one picture request on its way per
window; a request not answered within 2 seconds is given up on (its frame
destroyed and its file closed) and may be asked again; closing the
overview, or the switcher while the overview is not open, gives up on every
request still on its way. A picture that comes after its request was given
up on is not used.

The headless backend (Helix's tests) answers captures too, drawn in
software from the clients' shared-memory buffers at scale 1, as its
snapshot is: monitors with their shell surfaces and windows, windows by
their surfaces alone (a title bar asked for is left in the background
color, and the pointer is not drawn). So `PickColor` replies with the
color under the picked point and the overview shows window pictures in
headless sessions. A test that needs requests left unanswered sets
`HELIX_HEADLESS_NO_CAPTURE`.

With `HELIX_HEADLESS_GPU` set to a GPU's render node, the headless backend
also draws every monitor with that GPU each frame, off-screen, as bare
hardware would show it (without scan-out planes), offers GPU buffers
(`zwp_linux_dmabuf_v1`, and explicit sync when the GPU has it), presents
`wp_presentation` feedback for what it drew, and answers captures and its
snapshots from those drawings. Tests use it to run apps that draw with the
GPU (browsers) as on hardware. Its test input also takes `wheel STEPS`, a
mouse wheel turned by notches (`value120`), and with two monitors the
second one's snapshot is written next to the first (`NAME-2.png`).

## Input methods (Helix)

The compositor offers `zwp_text_input_v3` to every client, and
`zwp_input_method_v2` and `zwp_virtual_keyboard_v1` only to the shell it
launched. The shell is the session's input method (for `ibus` input
sources, `contracts/gsettings/input-settings.md`): while it grabs the
keyboard, keys go to it, and it sends the app's text field committed and
pre-edit text, and the keys it does not use through its virtual keyboard.
Its candidate popups are placed next to the text cursor the app reports.

## Global keys (Helix)

The shell binds its keys through Helix's private `helix_keybindings_v1`
protocol. Bound keys do nothing while the session is locked, except
those the shell marks as working while locked (volume and brightness).
