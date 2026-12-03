[🌐 Languages](Home) · [🇬🇧 Home](EN-Home) · [🇫🇷 Français](FR-WickedWhims) · [🇪🇸 Español](ES-WickedWhims)

# Better Control — WickedWhims Integration

> **Optional integration for adult players**
>
> Requires Better Control and a compatible version of WickedWhims.
>
> This integration does not replace WickedWhims.

Better Control provides convenient access to selected WickedWhims autonomy settings directly from Live Mode.

The integration uses WickedWhims' existing configuration system rather than introducing its own animations or independent autonomy engine.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Installation

The following optional file is required:

`BetterControl_Behaviour_WickedWhims.package`

Install it alongside the main Better Control files.

WickedWhims itself must be installed separately.

✛ [Complete Installation Guide](EN-Installation)

## Compatibility

This integration is experimental and relies on internal WickedWhims functions.

An earlier implementation was developed and tested with WickedWhims v185k. This is a historical compatibility reference, not a guarantee of compatibility with newer versions.

Always consult the release notes accompanying your Better Control version.

## Opening the configuration menu

1. Enter Live Mode.
2. Click a compatible sofa or loveseat.
3. Locate the WickedWhims configuration interactions provided by Better Control.

The sofa is only an access point for global settings.

Using these configuration interactions does not require the active Sim to sit on the sofa.

The available actions depend on the current settings and the installed versions.

## Global autonomy

The following interactions control WickedWhims' global autonomy switch.

| In-game interaction | Function |
| --- | --- |
| WickedWhims: Enable global sex autonomy | Enables global WickedWhims autonomy. |
| WickedWhims: Disable global sex autonomy | Disables global WickedWhims autonomy. |

These settings affect WickedWhims globally, not just the selected sofa, Sim or lot.

They do not change Better Control's general EA autonomy system.

## Global frequency settings

Better Control provides four configuration presets.

| In-game interaction | Preset |
| --- | --- |
| WickedWhims: Low overall sex autonomy frequency | Low |
| WickedWhims: Normal overall sex autonomy frequency | Normal |
| WickedWhims: High overall sex autonomy frequency | High |
| WickedWhims: Extreme overall sex autonomy frequency | Extreme |

Each preset modifies several native WickedWhims settings together.

These presets are specific to Better Control and should not be confused with WickedWhims' own default presets.

In particular, Normal does not necessarily restore WickedWhims' original configuration.

A frequency preset can be selected while global autonomy is disabled. Selecting a preset does not automatically enable the global autonomy switch.

The resulting behaviour remains dependent on WickedWhims' configuration, eligibility checks and available gameplay conditions.

## NPC-only autonomy

An additional mode allows Better Control to filter autonomous WickedWhims requests according to WickedWhims' NPC classification.

| In-game interaction | Function |
| --- | --- |
| WickedWhims: Enable NPC-only autonomy | Enables the NPC-only filter. |
| WickedWhims: Disable NPC-only autonomy | Disables the NPC-only filter. |

The filter requires both participants in a relevant autonomous request to be classified as NPCs by WickedWhims.

The NPC-only controls are available when global WickedWhims autonomy is enabled.

This classification should not be confused with Better Control's Autonomous Sim Status for household members.

An autonomous household Sim does not necessarily become an NPC according to WickedWhims.

✛ [Understanding Sim control and autonomy](EN-Core)

## Saved settings

Global autonomy and frequency settings are saved through WickedWhims' native configuration manager.

The NPC-only preference is stored separately in:

`better_control_settings.json`

It is disabled by default when no previous setting exists.

Changing settings directly through WickedWhims may cause the current configuration to differ from Better Control's presets.

## Important limitations

- Better Control's sofa menu modifies global settings, not individual furniture settings.
- The integration does not provide animations.
- Compatibility depends on WickedWhims' internal implementation.
- Disabling NPC-only mode does not restore previous global frequency settings.
- Removing the optional package does not automatically restore settings previously saved by WickedWhims.

Keep a backup of your original configuration before experimenting with alternative presets.

## Troubleshooting

| Problem | Check or solution |
| --- | --- |
| The configuration menu is missing | Check the Better Control core files, optional package, WickedWhims installation and script mod settings. |
| The menu is missing on a particular sofa | Try another compatible sofa or loveseat. |
| Some actions are unavailable | Check the current global autonomy state and the settings already applied. |
| NPC-only controls are missing | Verify that global autonomy is enabled and that your installed versions support this feature. |
| Behaviour differs from expectations | Review WickedWhims' native settings and the eligibility of the Sims involved. |
| Problems appear after a WickedWhims update | Check the release notes and temporarily remove the optional integration if necessary. |

When reporting an issue, include the game version, Better Control version, WickedWhims version and relevant diagnostic information.

## Removing the integration

1. Disable NPC-only mode if it is active.
2. Restore your preferred settings directly through WickedWhims.
3. Save your game and close it completely.
4. Remove `BetterControl_Behaviour_WickedWhims.package`.
5. Keep Better Control's core files if you wish to continue using its other features.

Removing this integration does not uninstall WickedWhims.

✢–✢–✢–✢–✢–✢–✢–✢–✢

*More freedom. More immersion. Your world, your way.*
