[🌐 Languages](Home) · [🇬🇧 Home](EN-Home) · [🇫🇷 Français](FR-Dance) · [🇪🇸 Español](ES-Dance)

# Better Control — Dance Behaviour

*Bring rhythm and spontaneity to your Sims' world.*

> **Optional behaviour add-on for The Sims 4**
>
> Requires the main Better Control mod.

Dance Behaviour encourages eligible Sims to dance spontaneously, bringing more activity to parties, nightclubs, public venues and everyday neighbourhood life.

The module builds upon existing EA/Maxis dance interactions rather than introducing custom dance animations.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Installation

Install a compatible version of Better Control and the following optional file:

`BetterControl_Behaviour_Dance.package`

Place the package alongside the main Better Control files.

✛ [Complete Installation Guide](EN-Installation)

## Which Sims are affected?

| Sim status | Dance Behaviour |
| --- | --- |
| Ordinary non-household Sim | Eligible |
| Autonomous household Sim | Eligible |
| Temporarily controlled non-household Sim | Excluded |
| Ordinary household Sim | Excluded |

The module respects the distinction between ordinary household members, autonomous household members and temporarily controlled Sims.

✛ [Understanding Sim control and autonomy](EN-Core)

## Activating Dance Behaviour

1. Enter Live Mode.
2. Click a compatible door, gate or arch.
3. Select **Enable dance behavior**.
4. Choose your preferred intensity.

The setting applies globally to eligible Sims, not just to Sims near the selected object.

The behaviour is disabled by default when no previous setting exists.

## Intensity settings

Four intensity levels are available.

| In-game interaction | Internal probability filter | Minimum interval after a successful request | Maximum queue size before a request |
| --- | ---: | ---: | ---: |
| Dance setting: Low | 25% | 45 seconds | 0 |
| Dance setting: Normal | 45% | 30 seconds | 1 |
| Dance setting: High | 75% | 20 seconds | 1 |
| Dance setting: Extreme | 100% | 12 seconds | 2 |

Normal is the initial intensity when no previous setting exists.

The probability values describe an internal random filter, not the percentage of Sims that will dance.

Intervals use real-world seconds rather than Sim minutes.

A successful interaction request does not guarantee that the Sim will begin dancing immediately.

### Choosing an intensity

- **Low:** occasional dancing with fewer scripted requests.
- **Normal:** a balanced starting point for everyday gameplay.
- **High:** more frequent dance requests, suitable for parties and lively venues.
- **Extreme:** the most persistent setting, intended for particularly energetic scenes and experimentation.

## How it works

The module combines a hidden gameplay buff with additional requests for existing dance interactions.

It searches for compatible dance interactions offered by objects in the current zone and checks their availability.

Supported opportunities depend on the objects, game content and interactions available.

The request system attempts to avoid Sims who are already dancing, have too many queued interactions or have certain critical needs.

EA's interaction tests, autonomy, routing and other gameplay restrictions still apply.

These safeguards are intended to limit disruption, but cannot guarantee that dancing will never interfere with another activity.

## Compatible dance opportunities

Depending on installed game content, suitable opportunities may include:

- Stereos.
- Dance floors.
- DJ booths.
- Other objects offering compatible native dance interactions.

The module does not create music sources or unlock unavailable interactions.

## Saved settings

Dance Behaviour's activation state and intensity are stored in:

`better_control_settings.json`

These settings are designed to persist between game sessions and zone changes.

Keep this file when updating Better Control if you wish to preserve your preferences.

The settings are external to individual game saves and are not separate settings for each door, lot or household.

## Deactivating Dance Behaviour

Click a compatible door, gate or arch and select:

**Disable dance behavior**

Better Control removes the associated gameplay buff from instantiated Sims and stops its periodic dance request service.

Dance interactions already running or queued may not stop immediately.

## Gameplay ideas

### Everyday neighbourhood life

Choose Low or Normal to introduce occasional spontaneous dancing without deliberately encouraging constant activity.

### Parties and nightclubs

Choose High to encourage a more energetic atmosphere around compatible dance objects.

### Screenshots and storytelling

Experiment with Extreme when creating lively social scenes. Return to a lower intensity afterwards if necessary.

## Troubleshooting

| Problem | Check or solution |
| --- | --- |
| Dance settings are missing | Check the optional package, core files and script mod settings. Try a compatible door or gate. |
| A household Sim does not dance autonomously | Check whether Autonomous Sim Status is enabled. |
| A temporarily controlled Sim is excluded | This is intentional. Release the Sim to restore their ordinary eligibility. |
| Sims are not dancing | Check available dance objects, interaction restrictions, current activities and needs. |
| Sims dance too frequently | Reduce the intensity or disable the behaviour. |
| Dancing continues after deactivation | Existing interactions may need to finish. Deactivation does not necessarily cancel them. |

## Removal

1. Disable Dance Behaviour in-game.
2. Save your game and close it completely.
3. Remove `BetterControl_Behaviour_Dance.package`.
4. Keep the main Better Control files if you wish to continue using its core features.

Always check the compatibility information accompanying your release.

✢–✢–✢–✢–✢–✢–✢–✢–✢

*More freedom. More immersion. Your world, your way.*
