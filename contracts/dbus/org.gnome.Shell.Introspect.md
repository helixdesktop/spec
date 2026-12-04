# org.gnome.Shell.Introspect — behavioral notes

Companion to `org.gnome.Shell.Introspect.xml`. GNOME Shell's view of the
running apps and their windows, used by tools written against GNOME
(xdg-desktop-portal-gnome's window chooser, remote desktop and screen
sharing tools).

## Bus name, object and callers

- Bus name: `org.gnome.Shell.Introspect` (GNOME Shell also serves it on
  the connection that owns `org.gnome.Shell`; Helix's shell does too)
- Object: `/org/gnome/Shell/Introspect`
- `version`: 3
- Callers: processes of the user outside an app sandbox. Others get
  `org.freedesktop.DBus.Error.AccessDenied`. GNOME Shell also lets any of
  the user's processes in while `org.gnome.shell development-tools` is
  true (its default), and a caller on its allow list; Helix does neither,
  so sandboxed apps are always refused (helixdesktop/desktop#337).

## GetWindows

`a{ta{sv}}`: the windows of apps, keyed by window id. Helix lists the
windows its shell lists (the window list's windows; override-redirect
windows, splash screens and the like are left out) and uses the window
list's ids, the same ids `org.helixdesktop.Windows` and `helixctl` show.
Each window has:

| Key | Type | Meaning |
|-----|------|---------|
| `app-id` | `s` | The app's desktop file id; `window:<id>` for a window of no known app |
| `client-type` | `u` | 0 Wayland, 1 X11 |
| `is-hidden` | `b` | Not shown (minimized, or on another workspace) |
| `has-focus` | `b` | Focused |
| `width`, `height` | `u` | Its size |
| `title` | `s` | Left out when it has none |
| `wm-class` | `s` | X11: `WM_CLASS`'s class; Wayland: the app id. Left out when empty |
| `sandboxed-app-id` | `s` | A sandboxed app's id: a Flatpak's (`/.flatpak-info` `[Application]` `name`, as xdg-desktop-portal reads it) or a snap's name (from its AppArmor label `snap.<name>.<app>`, as mutter reads it). Left out outside a sandbox |

`sandboxed-app-id` is the window object's `sandboxed_app_id`
(`org.helixdesktop.Windows`). For an X11 window it is looked up through
`_NET_WM_PID`, the app's word (mutter asks the X server with XRes
instead); an X11 app in a Flatpak gives its PID inside the sandbox, which
usually matches no sandboxed process, so it is often left out.

## GetRunningApplications

`a{sa{sv}}`: the apps with windows (as `app-id` above). The focused app has
`active-on-seats` (`as`, `["seat0"]`); other apps have no keys.

## Signals and properties

- `WindowsChanged`: a window opened, closed, was renamed or took the
  focus. `RunningApplicationsChanged`: the set of apps with windows, or
  the focused one, changed.
- `AnimationsEnabled`: `org.gnome.desktop.interface enable-animations`.
- `ScreenSize`: the size of the area all monitors span (layout
  coordinates).
