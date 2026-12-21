# Tiling Presets (GNOME Shell Extension)

Presets and App Presets for every GNOME workspace (GNOME Shell 51).

- **Workspace Presets**: set a window limit and tiling layout (`Auto`, `Side by side`, `Stacked`, `Master left`, `Master right`, `Columns`, `Grid`, or `Floating`) per workspace or as a global default. New windows that do not fit move on to the next workspace with room.
- **App Presets**: save the apps on a workspace and their arrangement, and restore them with one click or once at login.
- **Workspace Numbers & Focus Border**: optional Omarchy-style workspace numbers in the top bar, active window accent border, title-bar double-click floating, and optional navigation shortcuts.

## Install / Pack

```bash
cd tiling-presets@ubruckhaus.github.io
gnome-extensions pack --force \
  --extra-source=appPresets.js \
  --extra-source=config.js \
  --extra-source=doubleClick.js \
  --extra-source=focusBorder.js \
  --extra-source=gnomeOverrides.js \
  --extra-source=icons \
  --extra-source=indicator.js \
  --extra-source=keys.js \
  --extra-source=layouts.js \
  --extra-source=LICENSE \
  --extra-source=shortcuts.js \
  --extra-source=tiler.js \
  --extra-source=workspaceNumbers.js \
  --extra-source=workspacePins.js
```

## License

See [LICENSE](tiling-presets@ubruckhaus.github.io/LICENSE).
