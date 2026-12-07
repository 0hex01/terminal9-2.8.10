# Terminal9 Bash Plugins

Terminal9 sources regular `*.bash` files in these locations for interactive
Bash panes, in this order:

1. `$TERMINAL9_RESOURCE_ROOT/plugins` (bundled/system plugins)
2. `$TERMINAL9_SOURCE_ROOT/plugins` (build-tree plugins)
3. `$TERMINAL9_PLUGIN_DIR` (an optional extra plugin directory)
4. `${XDG_CONFIG_HOME:-$HOME/.config}/terminal9/plugins` (user plugins)

Files load alphabetically within each directory. If two directories contain
the same filename, the later directory's copy replaces the earlier one;
different filenames all load. A plugin is a Bash script; for example:

```bash
terminal9_hello() {
    printf 'Hello from a Terminal9 plugin.\n'
}
```

The bundled `example.bash` defines `terminal9_hello`. After installing a plugin,
open a new Terminal9 pane and run `terminal9_hello`.

From a Terminal9 Bash pane, install and load a plugin in one command:

```sh
plugin /path/to/my-plugin.bash
```

This copies the file into the user plugin directory and sources it in the
current pane; the copy loads automatically in later panes. `list plugins`
shows plugins loaded in the current pane. `delete plugins` presents the
persistent user plugins for selection and confirmation. Deleting a file
removes only the user-installed copy. A same-named project or system plugin
may still load from its own directory. Definitions already loaded in the
current pane remain until that pane closes.

Plugins are trusted shell code and run with the same permissions and isolation
as the pane. Do not install plugins you do not trust. Plugins are not loaded
inside the separate `9vm` guest.

## Native GTK Plugins

Terminal9 2.8.7 adds a second plugin type: an in-process GTK shared module
(`*.so`) implementing the ABI in `terminal9-native-plugin.h`. Modules are
loaded at startup from the same system, build-tree, optional, and user plugin
directories as Bash plugins. Set `TERMINAL9_WINDOW_PLUGIN=<id>` to let that
module take over the entire Terminal9 window. The ordinary terminal UI is not
created in takeover mode.

The host API provides window title/close helpers, integrated top-level menus
and menu accelerators, a safe per-plugin configuration directory, and an
information dialog. Native modules can use their own widget tree as the
window's complete application area while Terminal9 retains the native
titlebar, window controls, and host menus. The example module demonstrates
full-window takeover. Build it with
`make native-example-plugin`, then launch with
`TERMINAL9_NATIVE_PLUGIN_DIR` pointing at the directory containing the `.so`
and `TERMINAL9_WINDOW_PLUGIN=example.native`.

Native modules execute inside the Terminal9 process, with its full permissions.
They can access process memory and can crash the host. Install only code you
trust. The ABI version and descriptor size are checked before a module is used;
incompatible modules are skipped. Restart Terminal9 after adding, replacing, or
removing a native module.

## ClientWeb

ClientWeb uses the same native window ABI. Its Bash plugin builds the module
with `make clientweb-native-plugin` and installs `clientweb-native.so` in the
user plugin directory before launching Terminal9. `clientweb <address>` uses
takeover mode so the full ClientWeb workspace fills the Terminal9 window, with
its real interactive WebKit view. The old Bash plugin interface remains
available for shell commands and can launch the native module with a target.
