[🌐 Languages](Home) · [🇬🇧 Home](EN-Home) · [🇫🇷 Français](FR-Core) · [🇪🇸 Español](ES-Core)

# Better Control — Core Features

*Control who you want, when you want, without losing the spirit of The Sims 4.*

Better Control gives you greater freedom over Sim selection and autonomy without permanently changing household membership.

The following features are part of the core mod and do not require any optional behaviour modules.

✛ [Installation Guide](EN-Installation)

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Understanding Sim control

Better Control separates three concepts:

- Household membership.
- Player control.
- Autonomous behaviour.

These concepts are related but do not necessarily have to share the same state.

| Sim status | Active household member | Player control | General autonomy |
| --- | --- | --- | --- |
| Ordinary household Sim | Yes | Yes | EA settings |
| Ordinary non-household Sim | No | No | EA systems |
| Temporarily controlled Sim | No | Yes | Disabled |
| Autonomous household Sim | Yes | Yes | Full |

## Temporarily controlling non-household Sims

Better Control allows you to take temporary control of eligible Sims outside your active household.

### Taking control

1. Enter Live Mode.
2. Click an eligible non-household Sim.
3. Open the **Actions** menu.
4. Select **Make Selectable**.

The Sim is added to the selection bar without permanently joining your household.

Better Control attempts to select the newly controlled Sim automatically.

You can also switch between your household Sims and temporarily controlled Sims using the selection bar.

### What changes?

While a non-household Sim is temporarily controlled:

- The Sim becomes selectable.
- General autonomy is disabled.
- Better Control attempts to prevent certain automatic departures.
- Needs, relationship and inventory information are refreshed when the Sim is selected.
- Applicable optional Better Control behaviours are suspended for that Sim.

The Sim remains a member of their original household.

### Residential visits

Better Control uses EA's existing residential visitor permissions to help temporarily controlled Sims enter the active household's home.

This does not grant unrestricted access to every locked door, private room or restricted location.

EA's routing and other access restrictions may still apply.

### Releasing a Sim

Click the temporarily controlled Sim and select:

**Actions → Remove Control**

The Sim is removed from the selection bar and returns to their ordinary gameplay status.

Better Control removes the residential permission associated with its temporary control and reapplies eligible optional behaviours.

If necessary, it attempts to switch control to another valid Sim.

## Autonomous household Sims

Would you prefer to concentrate on one Sim whilst the other members of your household live their own lives?

Better Control allows individual household members to use full autonomy without removing them from the household or permanently preventing player control.

### Enabling autonomous status

1. Click an eligible member of your active household.
2. Open **Actions**.
3. Select **Enable Autonomous Sim Status**.

The Sim remains a household member and can still be selected and controlled.

Better Control enables full autonomy and autonomy randomisation for this Sim.

The mod may switch the currently active Sim when this status is enabled.

### Playing an autonomous household Sim

You can select an autonomous household Sim from the selection bar and give them instructions.

Selecting the Sim does not automatically disable their autonomous status.

This makes it possible to alternate between direct control and more independent behaviour without changing household membership.

### Restoring ordinary autonomy

Click the autonomous household Sim and select:

**Actions → Disable Autonomous Sim Status**

The Sim returns to the ordinary EA autonomy settings.

## Relationship panel

The core mod also integrates its Sim interactions into the relationship panel.

Depending on the target and the current game context, you may be able to access Better Control interactions through a Sim's relationship entry.

Availability remains subject to the interaction's eligibility conditions.

## Persistence and travelling

The two Better Control statuses have different persistence rules.

### Temporary control

Temporary control is not a permanent household or save-game membership change.

It is managed during the active zone/session and may be cleared when travelling or leaving the current zone.

You may need to make the Sim selectable again after travelling or reloading.

### Autonomous household status

The autonomous status of household Sims is designed to persist across game sessions and zone changes.

The implementation described here stores this information in:

`better_control_pnj_foyer.json`

Keep this file when updating Better Control if you wish to preserve the recorded autonomous statuses.

It is separate from the game's save files, so back it up alongside your saves when transferring or restoring your game data.

## Gameplay examples

### A visiting friend

Temporarily control a visiting friend to organise an outing or direct their activities without permanently adding them to your household.

Release them when you have finished.

### An independent household

Enable autonomous status for selected household members whilst concentrating on the Sim whose story you are currently playing.

You can still select those autonomous Sims whenever you wish to intervene.

### Storytelling

Alternate between temporary control of non-household Sims and autonomous household members to create more flexible scenes and stories.

## Compatibility and limitations

Better Control aims to preserve EA/Maxis' native gameplay systems.

Temporary control does not make an external Sim identical to an ordinary household member in every game system.

Some interactions, travel options, situations or interface features may remain subject to EA restrictions.

The implementation includes targeted adjustments for certain cooking and meal-consumption interactions. This does not guarantee that every recipe, crafting activity or special interaction will work.

Mods that modify Sim selection, household management, autonomy or visitor permissions may require additional compatibility checks.

## Returning to normal gameplay

Before uninstalling Better Control:

1. Release temporarily controlled non-household Sims.
2. Disable Autonomous Sim Status on the affected household members.
3. Restore the normal settings of installed optional modules.
4. Save your game and close it completely.

Keep a backup of your saves and follow the installation guide when removing the mod.

✢–✢–✢–✢–✢–✢–✢–✢–✢

*More freedom. More immersion. Your world, your way.*
