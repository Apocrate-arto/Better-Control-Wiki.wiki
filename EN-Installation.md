[🌐 Languages](Home) · [🇬🇧 Home](EN-Home) · [🇫🇷 Français](FR-Installation) · [🇪🇸 Español](ES-Installation)

# Better Control — Installation Guide

*Choose the features you need. Play your own way.*

Better Control is a modular gameplay mod for The Sims 4. Its core features work independently of the optional behaviour modules.

You do not need to install every module to enjoy Better Control.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Requirements

- The Sims 4.
- A version of Better Control compatible with your game version.
- Custom content and script mods enabled.
- WickedWhims, only if you wish to use the optional WickedWhims integration.

Always check the requirements and compatibility information provided with each release.

## Official downloads

✛ [Better Control on Patreon](https://www.patreon.com/Apocrate/posts/better-control-156465489)

✛ [Better Control on CurseForge](https://www.curseforge.com/sims4/mods/better-control)

Public releases, Early Access modules and special builds may have different availability and compatibility requirements.

## Installing the core mod

The core mod consists of two mandatory files:

```text
BetterControl.package
BetterControl.ts4script
```

1. Close The Sims 4 completely.
2. Download a compatible version of Better Control.
3. Extract the downloaded ZIP archive, if applicable.
4. Place both files in your game's Mods folder.
5. Enable custom content and script mods in the game options.
6. Restart the game completely.

Do not extract the contents of the `.ts4script` file itself.

## Locating the Mods folder

### Windows

```text
Documents/Electronic Arts/The Sims 4/Mods/
```

If your Documents folder is managed by OneDrive, the actual location may differ.

### macOS

```text
~/Documents/Electronic Arts/The Sims 4/Mods/
```

### Linux — Steam Proton

When running the game through Steam Proton, the Mods folder is located inside the game's compatibility prefix.

The Steam application ID for The Sims 4 is `1222670`.

An example installation path is:

```text
~/.steam/debian-installation/steamapps/compatdata/1222670/pfx/drive_c/users/steamuser/Documents/Electronic Arts/The Sims 4/Mods/
```

The exact path depends on your Steam library and Proton installation.

## Recommended folder organisation

Keep Better Control in a single dedicated subfolder:

```text
Mods/
├── Resource.cfg
└── BetterControl/
    ├── BetterControl.package
    └── BetterControl.ts4script
```

Script mods should not be placed more than one folder below the Mods directory.

Avoid unnecessary nested folders.

## Optional behaviour modules

All optional modules require a compatible version of the Better Control core mod.

Install only the modules you wish to use and that are available for your chosen release.

| Module | Required module files | Additional dependency |
| --- | --- | --- |
| Dance Behaviour | `BetterControl_Behaviour_Dance.package` | None |
| Passersby Behaviour | `BetterControl_Behaviour_Passersby.package` and `BetterControl_Behaviour_Passersby.ts4script` | None |
| WickedWhims Integration | `BetterControl_Behaviour_WickedWhims.package` | WickedWhims |

### Dance Behaviour

✛ [Dance Behaviour — Complete User Guide](EN-Dance)

Place the optional package alongside the core files.

Its configuration is accessible through eligible doors and gates in Live Mode.

### Passersby Behaviour

Install both Passersby files together.

Do not install the package without its matching script.

Do not combine the separate Passersby module with an older Better Control build that already includes the integrated Passersby system.

✛ [Passersby — Complete User Guide](Passersby-Module-Guide)

### WickedWhims Integration

✛ [WickedWhims Integration — Complete User Guide](EN-WickedWhims)

Install the optional package only if WickedWhims is installed.

This integration is experimental in the releases that identify it as such. Always check the supported WickedWhims version in the corresponding release notes.

## Complete installation example

If compatible versions of all optional modules are available and you wish to use them together:

```text
Mods/
├── Resource.cfg
└── BetterControl/
    ├── BetterControl.package
    ├── BetterControl.ts4script
    ├── BetterControl_Behaviour_Dance.package
    ├── BetterControl_Behaviour_Passersby.package
    ├── BetterControl_Behaviour_Passersby.ts4script
    └── BetterControl_Behaviour_WickedWhims.package
```

WickedWhims itself must also be installed separately to use its integration.

This example describes the modular file organisation, not a guarantee that every module is publicly available or compatible with every release.

## Updating Better Control

1. Back up your game saves.
2. Close the game completely.
3. Identify the existing Better Control files in your Mods folder.
4. Remove the outdated versions of the files you are replacing.
5. Install the new compatible files.
6. Check whether your optional modules also require an update.
7. Delete `localthumbcache.package` from the game's user-data folder.
8. Restart the game and test the core features.

Do not keep multiple versions of the same script or package.

Never replace mod files while the game is running.

## Standard and Debug versions

Some releases may provide a special Debug version for troubleshooting.

The Debug version can generate additional diagnostic information in:

```text
Mods/better_control.log
```

Use only the build specified by the release instructions.

Do not install duplicate Standard and Debug versions of the core mod together.

## Verifying the installation

In the game options, verify that both custom content and script mods are enabled.

After restarting, enter Live Mode and check the following:

| Feature | Where to check |
| --- | --- |
| Temporary Sim control | Actions menu of an eligible non-household Sim |
| Household autonomy | Actions menu of an eligible household Sim |
| Dance Behaviour | Door or gate |
| Passersby Behaviour | Lighting object on the active lot |
| WickedWhims Integration | Sofa, with the required integration and WickedWhims installed |

Optional module interactions are not expected to appear when their required files are absent.

Some interactions also depend on the current game state and the selected target.

## Removing optional modules

Before removing a module, restore its normal settings in-game whenever applicable.

For Passersby, select Mode 1 and disable NPC gathering.

Close the game completely before removing the corresponding module files.

Remove both Passersby files together.

The main Better Control files can remain installed.

## Uninstalling Better Control

For a clean removal:

1. Release temporarily controlled non-household Sims.
2. Disable Autonomous Sim Status on household Sims where applicable.
3. Restore the default settings of installed optional modules.
4. Save the game and close it completely.
5. Remove the Better Control files and their optional modules.
6. Delete `localthumbcache.package`.
7. Restart the game.

Keep a backup of your saves before uninstalling a script mod.

## Troubleshooting

If Better Control does not appear to work:

- Check that both mandatory core files are present.
- Verify that script mods are enabled.
- Check that the script files are not buried inside multiple folders.
- Remove duplicate or obsolete versions.
- Check the compatibility of the installed modules.
- Verify that the game is using the Mods folder you edited.
- Test Better Control without optional modules to isolate the issue.

When reporting a problem, include the game version, Better Control version, installed modules and steps to reproduce the issue.

✢–✢–✢–✢–✢–✢–✢–✢–✢

[← Back to Better Control](EN-Home) · [🌐 Choose a language](Home)
