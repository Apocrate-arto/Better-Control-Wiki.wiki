[🌐 Languages](Home) · [🇬🇧 Home](EN-Home) · [🇫🇷 Français](FR-Compatibility) · [🇪🇸 Español](ES-Compatibility)

# Better Control — Compatibility & Troubleshooting

*Preserving the spirit of The Sims 4 whilst expanding its possibilities.*

Better Control is designed to work with EA/Maxis' native gameplay systems whenever possible.

However, no script mod can guarantee compatibility with every game update, expansion or third-party modification.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Game compatibility

Always check the compatibility information accompanying your Better Control release.

After a major game update:

1. Back up your saves and mod configuration files.
2. Check whether Better Control has been confirmed compatible.
3. Check whether your optional modules require an update.
4. Verify that custom content and script mods are still enabled.
5. Test the mod using a separate test save before returning to an important household.

An expansion pack may provide additional gameplay opportunities, but Better Control does not unlock content you do not own.

## Compatibility with other mods

Better Control modifies selected aspects of Sim selection, autonomy, visitor permissions and optional gameplay behaviours.

Mods affecting the same systems may interact with Better Control.

| Mod category | Potential interaction |
| --- | --- |
| Sim selection and control | Competing management of selectable Sims. |
| Household management | Differences in household membership or selection handling. |
| Autonomy modifications | Competing autonomy settings or interaction priorities. |
| Visitor and door permissions | Conflicting residential access rules. |
| NPC population modifications | Competing population limits or spawning rules. |
| Ambient walkby modifications | Possible conflicts with Passersby. |
| Dance modifications | Competing buffs or dance interaction priorities. |
| WickedWhims integrations | Competing changes to native WickedWhims settings. |

These are potential conflict categories, not a confirmed list of incompatible mods.

## Control Any Sim and Control Any Sim — Reborn

Better Control and Control Any Sim provide related gameplay features.

I recommend using either Better Control or Control Any Sim / Control Any Sim — Reborn, rather than installing them together.

Remove the previous control mod according to its own uninstall instructions before switching.

## Optional modules

Each optional module has its own requirements and limitations.

- [Dance Behaviour](EN-Dance)
- [Passersby Behaviour](Passersby-Module-Guide)
- [WickedWhims Integration](EN-WickedWhims)

Do not combine the standalone Passersby extension with an older Better Control build that already includes the integrated Passersby system.

Use compatible module files belonging to the intended release.

## Known gameplay limitations

A temporarily controlled non-household Sim remains a member of their original household.

Consequently, some native interactions may still depend on actual household membership.

Possible limitations include:

- Certain cooking, crafting or object interactions.
- Residential access restrictions.
- Special situations and NPC responsibilities.
- Travel and zone transitions.
- Interface elements relying on native household membership.

Better Control includes targeted adjustments for certain interactions, but does not attempt to replace every household-related system in the game.

Full autonomy also remains subject to EA's interaction tests and gameplay restrictions.

✛ [Understanding Sim control and autonomy](EN-Core)

## Installation problems

| Problem | Check or solution |
| --- | --- |
| Better Control interactions are missing | Verify both mandatory core files and enable script mods. |
| The mod is listed but does not work | Check script depth, duplicate files and game compatibility. |
| An optional menu is missing | Verify its required files and the selected object. |
| Interaction names are blank | Check the matching package and its translation resources. |
| Some interaction names are in English | Translation coverage may vary by module and release. |
| Problems appeared after an update | Check for outdated files and incompatible modules. |

✛ [Complete Installation Guide](EN-Installation)

## Isolating a mod conflict

Use a separate test save whenever possible.

1. Back up your saves, Mods folder and configuration files.
2. Close the game.
3. Temporarily move other mods to a folder outside the game's Mods directory.
4. Keep Better Control's two core files installed.
5. Delete localthumbcache.package from the game's user-data folder.
6. Start the game and reproduce the issue.
7. Test optional Better Control modules individually.
8. Gradually restore your other mods and test again.

For larger mod collections, a 50/50 testing method may help identify conflicting files.

Do not overwrite an important save whilst testing with missing custom content or gameplay mods.

## Configuration files

Better Control may generate the following files:

| File | Purpose |
| --- | --- |
| better_control_settings.json | Stores mod preferences. |
| better_control_pnj_foyer.json | Stores autonomous household Sim statuses. |
| better_control.log | Diagnostic information when logging is enabled. |

These files are separate from the game's native saves.

Keep backups of the JSON files if you wish to preserve your Better Control preferences and autonomous Sim statuses.

Do not delete them as part of routine cache cleaning.

## Debug versions and diagnostic logs

Some releases may provide a Debug version containing additional diagnostic information.

When logging is enabled, look for:

`better_control.log`

The log is normally located in the Mods directory or the relevant mod location.

The availability and detail of diagnostic logs depend on the installed build and its logging configuration.

Do not install duplicate Standard and Debug builds together.

Consult the release instructions if a Debug version is requested for troubleshooting.

## Reporting a bug

A useful bug report should include:

- Your exact game version.
- Your Better Control version.
- Installed Better Control modules and their versions.
- WickedWhims version, if relevant.
- Operating system.
- A description of the problem.
- Steps to reproduce it.
- Expected and actual results.
- Whether the issue persists without other mods.
- Relevant lines from better_control.log, if available.
- A new lastException.txt file generated during the affected session, if available.

Screenshots can also help explain interface problems.

Remove personal information from diagnostic files before sharing them publicly.

## Where to report an issue

✛ [Better Control on Patreon](https://www.patreon.com/Apocrate/posts/better-control-156465489)

✛ [Better Control on CurseForge](https://www.curseforge.com/sims4/mods/better-control)

Community feedback helps improve Better Control and identify problems that may not appear in every gameplay environment.

Thank you for taking the time to report reproducible issues!

✢–✢–✢–✢–✢–✢–✢–✢–✢

*More freedom. More immersion. Your world, your way.*
