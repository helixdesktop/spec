# org.helixdesktop.Windows — behavioral notes (Helix)

Companion to `org.helixdesktop.Windows.xml` and
`org.helixdesktop.WindowPick.xml`. Helix-private: the compositor's live
view of every window, for `helixctl` (`helixctl(1)`,
helixdesktop/desktop#314) and other tools that need to find out why a
window behaves as it does. It shows what each app asked for (its Wayland
requests or X11 properties) and what Helix decided.

## Bus name, object and callers

- Bus name: `org.helixdesktop.Windows` (owned by the compositor)
- Object: `/org/helixdesktop/Windows`
- `Version` (property, `u`): 2 (2 added `Watch`, `Unwatch` and
  `WindowChanged`).
- Callers: processes of the session's user that are not in an app
  sandbox (Flatpak, snap; detected as for Wayland clients). Others get
  `org.freedesktop.DBus.Error.AccessDenied`. Unlike GNOME Shell's rule
  for `org.gnome.Shell.Introspect`, `org.gnome.shell development-tools`
  does not let sandboxed apps in (helixdesktop/desktop#337): it defaults
  to true, so GNOME's rule would let every sandboxed app list the user's
  windows and their titles.
- Never exposed: window contents (pixels) and the clipboard. Titles are.

## Answers

Every method but `PickWindow` returns a JSON document as a string. Keys
are only ever added (a client ignores keys it does not know); a value
that is not known is `null`. Sizes are `[width, height]`; rectangles are
`{ "x", "y", "width", "height" }` in layout (logical) coordinates unless
named `physical_*`. X window ids are strings, `"0x…"`.

- `ListWindows`: an array of window objects, topmost first, including
  windows the shell does not list (override-redirect menus and tooltips,
  splash screens).
- `GetWindow(id)`: one window object; an unknown id fails with
  `org.freedesktop.DBus.Error.Failed` ("no window …").
- `GetActiveWindow`: the focused window's object, or `null`.
- `ListOutputs`: an array of `{ name, description, geometry, scale,
  transform, mode: { width, height, refresh_mhz }, primary }`.
- `ListWorkspaces`: `{ count, active }`.
- `GetCompositor`: `{ version, backend ("drm", "nested" or "headless"),
  x11_window_manager ("helix", "smithay" or null when Xwayland is not
  running), x11_window_manager_selected (which one runs when Xwayland
  starts: "helix" with HELIX_XWM=helix), xwayland_display, xwayland_scale }`.

### Window ids

A window's id is the id the shell's window list (`helix_window_list_v1`)
gives it. Windows the shell does not list get ids from the same counter
when first seen, and keep them if they become listed. Ids are not reused
within a session.

### The window object

| Key | Meaning |
|-----|---------|
| `id`, `title`, `app_id` | Identity (X11: `app_id` is `WM_CLASS`'s class) |
| `desktop_file` | The app's desktop file id, matched as the shell matches it (`<app_id>.desktop` ignoring case, then `StartupWMClass`, then X11 `WM_CLASS`'s instance), or null |
| `pid`, `sandboxed` | The client's process and whether it is in an app sandbox (null: unknown). X11's `pid` is `_NET_WM_PID`, the app's word |
| `sandboxed_app_id` | A sandboxed client's app id: a Flatpak's (`/.flatpak-info` `[Application]` `name`) or a snap's name (its AppArmor label `snap.<name>.<app>`); null outside a sandbox or when it can't be told. GNOME's `sandboxed-app-id` (`org.gnome.Shell.Introspect`) |
| `kind` | `"wayland"` or `"x11"` |
| `listed`, `unlisted_because` | Whether the shell lists it (window list, switcher, overview), and if not why |
| `parent`, `modal` | Its parent's id (xdg_toplevel parent or `WM_TRANSIENT_FOR`), and whether it is modal |
| `geometry`, `physical_geometry`, `output`, `scale` | Where it is, on which monitor at which scale |
| `workspace` | The workspace index, or `"all"` |
| `stacking` | 0 is the top |
| `shown`, `focused`, `minimized`, `on_other_workspace` | State |
| `taken_over` | `"maximized"`, `"fullscreen"`, `"tiled_left"`, `"tiled_right"` or null |
| `always_on_top`, `wants_attention` | State |
| `frame` | `{ drawn_by: "helix" / "client" / "none", title_bar_height, why }` |
| `actions` | `move`, `resize`, `window_menu`: each `{ allowed, ways, why_not }` |
| `inhibitors` | `{ idle, shortcuts, xwayland_keyboard_grab }` |
| `activations` | The latest (at most 8, at most an hour old) requests to focus it: `{ by, result, ms_ago }`; `by` is e.g. `xdg_activation_v1`, `gtk_surface1.present`, `_NET_ACTIVE_WINDOW`, `the shell` |
| `icon` | Where its icon comes from (`xdg_toplevel_icon_v1`, `_NET_WM_ICON`) and its sizes, or null |
| `surface` | `{ id, buffer_size, buffer_scale, buffer_transform, preferred_fractional_scale, viewport, subsurfaces, popups, commits, last_commit_ms_ago, frame_callbacks_pending }` |
| `wayland` | Wayland windows: `{ decoration, parent, dialog, min_size, max_size, window_geometry, initial_configure_sent, last_configure, last_acked, configures_unacked, states, capabilities, tag, requests }` |
| `x11` | X11 windows: see below |

`wayland.decoration` is always `{ protocol: null, requested: null, mode:
"client_side" }`: Helix offers no xdg-decoration (as mutter).

`wayland.requests` is the window's latest (at most 16) `xdg_toplevel`
and `gtk_surface1` requests, oldest first, each `{ seq, ms_ago, request,
args, result, why }` (helixdesktop/desktop#334):

- `seq` counts the window's logged requests from 0, so a watcher can tell
  new entries from ones it has seen.
- `request` is the protocol's name, e.g. `xdg_toplevel.set_maximized`,
  `xdg_toplevel.resize`, `gtk_surface1.present`. Logged: `move`,
  `resize`, `set_maximized`, `unset_maximized`, `set_fullscreen`,
  `unset_fullscreen`, `set_minimized`, `show_window_menu`, `set_parent`,
  `set_min_size` and `set_max_size` of `xdg_toplevel`; `set_modal`,
  `unset_modal`, `present`, `request_focus` and `titlebar_gesture` of
  `gtk_surface1`. The sizes are double-buffered, so they are logged when
  a commit changes them. Titles and `set_app_id` are not logged.
- `args` has the arguments that tell: `serial`, `edges`
  (`bottom_right`, ...), `width`/`height`, `parent` (the parent's window
  id, or null), `output` (whether one was named), `x`/`y`, `startup_id`
  (whether one was given), `gesture` (`double_click`, `right_click`,
  `middle_click`).
- `result` is `granted` (done as asked), `applied` (taken as the
  window's state), `ignored` or `refused` (an activation refused: the
  window wants attention); `why` says why, or how it was granted (a
  pointer or touch grab, the focused app's own window), else null.

The log is kept cheaply: a fixed ring per window holding compact values,
put into words only when asked for.

`x11` has `window`, `window_manager` (`"helix"` or `"smithay"`),
`override_redirect`, `managed`, `mapped`, `wm_class` (`[instance,
class]`), `wm_transient_for`, `net_wm_pid`, `net_wm_window_type` (atom
names), `net_wm_state` (atom names), `wm_normal_hints` (`{ position,
size, min_size, max_size, size_increment, base_size, aspect,
win_gravity }`), `motif_wm_hints` (`{ flags, functions, decorations,
input_mode, status }`), `wm_protocols` (atom names), `net_startup_id`,
`wm_hints` (`{ input, urgent, initial_state }`), `gtk_frame_extents`,
`requested_geometry` (the last ConfigureRequest's), and with Helix's own
window manager `sync_request` (`{ counter, timed_out }`).

These are the values the window manager keeps, as the app last wrote
them, with either window manager; the compositor never waits for the X
server to answer. `net_wm_window_type` and `wm_protocols` are the whole
lists in the app's order, and `motif_wm_hints` all five words. Atoms
are named without asking the X server: one the window manager has no
name for is `"atom N"` (its number). Helix's own window manager keeps in
`net_wm_state` only the states it acts on; Smithay's keeps every state
the app set before mapping, plus those set since.

## Watching

`Watch(id)` subscribes the caller to `WindowChanged(id)` for window
`id`, or with 0 for every window (then also when one appears or goes
away). Calls add up; `Unwatch` drops them all, and so does leaving the
bus. One caller may watch at most 256 windows one by one
(`org.freedesktop.DBus.Error.LimitsExceeded`; 0 watches them all).
`Watch` is for the same callers as the rest; `Unwatch` is for anyone (it
only drops the caller's own watches).

`WindowChanged(u id)`: window `id`'s object changed, apart from the keys
that change all the time (`surface.commits`,
`surface.frame_callbacks_pending`, and every `*ms_ago`), or the window
appeared or went away (then `GetWindow` fails). A new `wayland.requests`
entry is a change. The signal carries no window data; ask `GetWindow`.

- **Unicast.** The signal is sent to each watcher alone (with a
  destination), never broadcast. Window ids and when windows change are
  not for sandboxed apps (helixdesktop/desktop#337), and a broadcast
  signal reaches anyone with a match rule; a unicast one reaches only its
  destination.
- **Rate.** The compositor looks only while someone watches, every 50 ms:
  at most 20 signals a second per window, changes in between coalesced.
  It compares the watched windows' objects with what they were, so every
  change is caught whatever its source (the client's requests, X11
  properties, Helix's moves, focus, stacking, workspaces).
- **No missed change.** When `Watch` returns, the compositor has noted how
  the watched windows are, so a change after that is told; a client calls
  `Watch` and then `GetWindow`.

`helixctl --watch` uses it, and asks every `--interval` with a compositor
without `Watch` (`Version` 1) or with `--all`.

## Picking

`PickWindow` returns the id of the window the user points at. The
compositor asks the shell, which serves `org.helixdesktop.WindowPick` at
`/org/gnome/Shell/Screenshot` (bus name `org.gnome.Shell`) and answers
only the owner of `org.helixdesktop.Windows`. The shell shows its window
picker ("Click a window, or arrows and Enter, to inspect it · Esc to
cancel"): a click or tap picks the point under it; the arrow keys move a
point and Enter picks it; Escape or a right click cancels. `PickPoint`
returns the point in layout coordinates, and the compositor answers with
the topmost window there (a window's frame counts as the window).

Errors (`org.freedesktop.DBus.Error.Failed`): "Operation was cancelled";
"another selection is in progress" (a screenshot pick or another inspect
pick is open); "no window at x,y". Without the shell, `NotSupported`.

## Logging

With `RUST_LOG=helix_comp::windows=debug` in the compositor's environment,
each window's object is logged when it is mapped.
