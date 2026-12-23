# Pistachio

Pistachio is a mod loader with prebuilt mod menus and mods/utilities for various games and things on the loader.

## Features

- **One-click mods:** select a mod and press **Inject** to run it. Press **Stop** to end it.
- **Easy installs:** drag a `.zip` onto the window or use **Add Mod**.
- **Find things fast:** search, filter by status or tag, sort by name or status, and pin your favourites to the top.
- **Accounts:** local profiles with their own pins, plus PNG, JPG, animated GIF or MP4 avatars.
- **System tray:** launch and stop pinned mods without opening the window.
- **Developer tools:** a live console for mod output, with shortcuts to the mod folder and manifest.

## Requirements

- Windows (the platform Pistachio is built around)
- Python 3.9 or newer
- PyQt6

Individual mods may need extra packages or hardware.

## Getting started

1. Download the latest release and extract it.
2. Install PyQt6:

   ```bash
   pip install PyQt6
   ```

3. Double-click `main.pyw`, or run:

   ```bash
   python main.pyw
   ```

4. Create your profile, pick a mod and press **Inject**.

## Installing mods

Drag a mod `.zip` onto Pistachio, or press **Add Mod**. You can also place a mod folder in `games/` yourself and press **F5** to reload.

> [!WARNING]
> Mods are scripts that run with the same permissions as you. A malicious or badly written mod can damage your device, steal your data or get your game accounts banned. Only install mods from sources you trust.

## Making a mod

A mod is a folder containing a launcher script and a `pistachiomanifest.json` file:

```text
games/
└── my-mod/
    ├── pistachiomanifest.json
    ├── mod.py
    ├── thumbnail.png
    └── screenshot.png
```

```json
{
    "name": "My Mod",
    "launcher": "mod.py",
    "description": "What the mod does.",
    "status": "Working",
    "version": "1.0.0",
    "author": "Your name",
    "tags": ["utility"],
    "thumbnail": "thumbnail.png",
    "screenshot": "screenshot.png"
}
```

| Field | Default | Purpose |
| --- | --- | --- |
| `name` | Folder name | Name shown in the list |
| `launcher` | `mod.py` | Python script run by **Inject** |
| `description` | `No description provided.` | What the mod does |
| `status` | `Unknown` | Status label and colour |
| `version` | Empty | Mod version |
| `author` | Empty | Mod creator |
| `tags` | `[]` | Used for search and filtering |
| `thumbnail` | None | List image |
| `screenshot` | None | Banner image |

Common status values:

- 🟢 `Working`, `Stable`
- 🔵 `WIP`, `Beta`, `Experimental`
- 🟡 `Outdated`, `Unstable`, `Maintenance`
- 🔴 `Broken`, `Patched`, `Offline`

To share a mod, zip its folder, including the manifest.

## Settings

Pistachio saves its settings to `settings.json`. If mods won't start because `python` isn't found, change `pythonCommand`:

```json
"pythonCommand": "py -3"
```

Crashes in the loader are logged to `pistachio_error.log`.

## Disclaimer

Modding can break a game's terms of service and may get your account banned. Use Pistachio and its mods at your own risk.
