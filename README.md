# Clock

A vertical-bar fork of YASB's Clock widget: the time and date, with a calendar, alarms and timers.

```
yasbc addons install https://github.com/Omega9/omega9.clock
```

The bar label is `HH\nmm` (hours over minutes) by default and is centered; cards and popups have square corners (`radius: 0`). All options live in `Clock.qml`; change `format` back to `HH:mm` if you prefer one line.

## Install all omega9 addons at once

`install-all.ps1` installs all 17 `omega9.*` addons from GitHub using `yasbc`. Addon folders that already exist are skipped, so no files are overwritten, and `config.yaml` is not changed.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install-all.ps1
```

Or run it directly from GitHub:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/Omega9/omega9.clock/main/install-all.ps1 | iex"
```

To remove all `omega9.*` addons later, run `uninstall-all.ps1`; their folders are moved to the Recycle Bin and `config.yaml` is not changed:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall-all.ps1
```
