# D-Bus contracts

Initial public contracts extracted for GNOME 51 compatibility.

## Included

- `org.gnome.SessionManager.xml` — session lifecycle, inhibit, logout/shutdown
- `org.gnome.SessionManager.ClientPrivate.xml`, `org.gnome.SessionManager.Inhibitor.xml` — session client and inhibitor objects
- `org.gnome.SessionManager.EndSessionDialog.xml` — logout/shutdown confirmation (served by the shell)
- `org.gnome.Mutter.DisplayConfig.xml` — multi-monitor configuration
- `org.gnome.Mutter.IdleMonitor.xml` — idle time and activity watches
- `org.freedesktop.PolicyKit1.AuthenticationAgent.xml` — polkit authentication agent (served by the shell)
- `org.freedesktop.GeoClue2.Agent.xml` — GeoClue's location agent (served by the shell) and the Manager calls it makes
- `org.freedesktop.NetworkManager.SecretAgent.xml` — NetworkManager's secret agent (served by the shell, Wi-Fi passwords)
- `org.bluez.Agent1.xml` — BlueZ's pairing agent (served by the shell)
- `org.gnome.keyring.internal.Prompter.xml` — gcr's system prompter (served by the shell)
- `org.gnome.Shell.SearchProvider2.xml` — app search providers (called by the shell)
- `org.gnome.Shell.Screencast.xml` — screen recording (served by the shell)
- `org.gnome.Shell.xml` — shell control (overview, OSD, accelerators)
- `org.gnome.Shell.Screenshot.xml` — screenshots, area selection, color picking (served by the shell)
- `org.gnome.Shell.Introspect.xml` — running apps and their windows (served by the shell)
- `org.gnome.Shell.Extensions.xml` — listing and switching GNOME Shell extensions, which Helix does not run (served by the shell)
- `org.kde.StatusNotifierWatcher.xml`, `org.kde.StatusNotifierItem.xml`, `com.canonical.dbusmenu.xml` — apps' status icons and their menus (the watcher is served by the shell; items and menus by apps), notes in `org.kde.StatusNotifierItem.md`
- `org.gnome.ScreenSaver.xml` — lock state and locking
- `org.freedesktop.Notifications.xml`, `org.gtk.Notifications.xml` — notifications
- `org.freedesktop.Application.xml` — application activation (called by the shell)
- `org.freedesktop.impl.portal.{Access,Account,AppChooser,Background,Wallpaper,Lockdown,Notification,Print,FileChooser,GlobalShortcuts}.xml` — more portal backend interfaces (served by `helix-portals`)
- `org.helixdesktop.PortalDialog.xml` — Helix-private: dialogs and running apps the portal backends ask the shell for
- `org.freedesktop.impl.portal.{Settings,Inhibit,Screenshot,ScreenCast,RemoteDesktop,Request,Session}.xml` — XDG portal backend interfaces (xdg-desktop-portal 1.22.1)
- `org.helixdesktop.DisplayChangeDialog.xml` — Helix-private: the shell asks whether to keep a display change (called by the compositor)
- `org.gnome.Mutter.ScreenCast.xml` — recording monitors into PipeWire streams (served by the compositor)
- `org.gnome.Mutter.RemoteDesktop.xml` — remote input, Notify* and EIS (served by the compositor)
- `org.freedesktop.a11y.KeyboardMonitor.xml` — key events and key grabs for screen readers (served by the compositor)
- `org.helixdesktop.ScreenEffects.xml` — Helix-private: grayscale for screen time limits (served by the compositor)
- `org.helixdesktop.ClickType.xml` — Helix-private: the dwell click type (served by the compositor; described in `contracts/gsettings/a11y-mouse.md`)
- `org.helixdesktop.ScreenCastChooser.xml`, `org.helixdesktop.ScreenCastState.xml` — Helix-private: the shell asks what to share; the compositor says whether sharing is on
- `org.helixdesktop.Windows.xml`, `org.helixdesktop.WindowPick.xml` — Helix-private: the live windows for `helixctl` (served by the compositor), and the pick the compositor asks the shell for
- `org.gnome.SettingsDaemon.Color.xml` — Night Light state (served by the shell)
- `org.freedesktop.IBus.xml` — the part of IBus Helix's shell calls as the input method; not implemented by Helix
- `org.mpris.MediaPlayer2.Player.xml` — the part of MPRIS Helix calls on media players (playback keys); not implemented by Helix
- `org.a11y.atspi.md` — what the shell publishes on the accessibility bus (AT-SPI's interfaces are at-spi2-core's; served by the shell)
- `org.freedesktop.login1.xml` — the subset of systemd-logind Helix calls (power, sessions, sleep inhibitors, brightness); not implemented by Helix

Behavioral notes that XML cannot express live in companion `.md` files
(`org.gnome.SessionManager.md`, `org.gnome.Mutter.IdleMonitor.md`,
`org.gnome.Mutter.DisplayConfig.md`, `org.gnome.Shell.md`, `org.gnome.Shell.Extensions.md`, `org.gnome.Shell.Screenshot.md`, `org.gnome.ScreenSaver.md`, `org.freedesktop.Notifications.md`,
`org.gtk.Notifications.md`, `org.freedesktop.Application.md`,
`org.gnome.SessionManager.EndSessionDialog.md`,
`org.freedesktop.impl.portal.md`, `org.freedesktop.login1.md`,
`org.helixdesktop.DisplayChangeDialog.md`, `org.mpris.MediaPlayer2.Player.md`,
`org.gnome.Mutter.ScreenCast.md`, `org.helixdesktop.ScreenCastChooser.md`,
`org.gnome.SettingsDaemon.Color.md`, `org.freedesktop.GeoClue2.Agent.md`,
`org.gnome.evolution.dataserver.md`, `org.freedesktop.NetworkManager.SecretAgent.md`, `org.bluez.Agent1.md`,
`org.bluez.obex.md`, `org.freedesktop.a11y.KeyboardMonitor.md`,
`org.helixdesktop.Windows.md`, `org.gnome.Shell.Introspect.md`).

## The shell's two connections

*Helix's choice:* the shell owns `org.freedesktop.Notifications`,
`org.gtk.Notifications`, `org.gnome.ScreenSaver` and
`org.kde.StatusNotifierWatcher` on a connection of their own, which
serves only those interfaces. Everything else the shell serves
(`org.gnome.Shell` and the interfaces at its other paths) is on its main
connection. Sandboxed apps are commonly allowed to talk to those four
names, and a sandbox's D-Bus proxy lets an app call any object on a
connection that owns a name it may talk to. Signals of those interfaces
(e.g. `NotificationClosed`, `ActiveChanged`) come from that connection,
and the shell calls status icons' items and menus from it too.

Interfaces meant only for parts of the desktop check their caller as
well: `GrabAccelerator(s)` and `UngrabAccelerator(s)` (`org.gnome.Shell.md`),
`org.helixdesktop.PortalDialog` (the portal backend only),
`org.helixdesktop.Extensions1` (`contracts/extensions/README.md`) and
`org.helixdesktop.BluetoothSendTo` (`org.bluez.obex.md`; the last two
refuse callers inside an app sandbox). `org.helixdesktop.Agent1` and
`org.helixdesktop.AgentAccess1` (Agent Access, `contracts/agent-access/`)
refuse sandboxed callers and run their own policy check.
`org.helixdesktop.Windows` and `org.gnome.Shell.Introspect` refuse
sandboxed callers (whatever `org.gnome.shell development-tools` says), and
`org.helixdesktop.WindowPick` answers only the compositor.

## Notes

These are clean-room extractions of the public introspection interfaces from upstream GNOME 51 and xdg-desktop-portal sources.

The `org.gnome.*` interface shapes (members, argument types and directions,
property access) were checked against the upstream 51.0 tags on 2026-11-11. They represent the contract surface, not implementation code.

Additional interfaces (RemoteDesktop, more portals, etc.) will be added as the living spec grows.
