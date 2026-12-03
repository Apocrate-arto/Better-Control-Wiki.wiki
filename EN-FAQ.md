[🌐 Languages](Home) · [🇬🇧 Home](EN-Home) · [🇫🇷 Français](FR-FAQ) · [🇪🇸 Español](ES-FAQ)

# Better Control — Frequently Asked Questions

Find quick answers to common questions about Better Control, its core features and optional behaviour modules.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## General questions

### What is Better Control?

Better Control is a modular gameplay mod for The Sims 4 that gives you greater freedom over Sim selection, player control and autonomous behaviour whilst remaining as close as possible to EA/Maxis' native gameplay systems.

### What is the difference between Better Control and Control Any Sim — Reborn?

Control Any Sim — Reborn represents an earlier chapter of my modding journey.

Better Control is a separate project designed around temporary Sim control, household autonomy and modular gameplay features.

Better Control is the recommended choice for players interested in these additional possibilities.

### Can I install both mods together?

Installing Better Control and Control Any Sim — Reborn together is not recommended.

Both mods address related aspects of Sim control, which may lead to conflicting behaviour.

Choose one of them.

### Do I need every optional module?

No. The two main Better Control files are sufficient to use the core features.

Dance Behaviour, Passersby Behaviour and WickedWhims Integration are optional additions.

✛ [Installation Guide](EN-Installation)

## Sim control and autonomy

### Can I control any Sim?

Better Control allows you to temporarily control eligible non-household Sims through the Make Selectable interaction.

Some Sims or special game situations may remain subject to eligibility restrictions.

### Does temporary control add a Sim to my household?

No. Temporary control makes a Sim selectable without permanently transferring them into your active household.

### Why does a temporarily controlled Sim stop acting autonomously?

This is intentional.

Better Control disables general autonomy for temporarily controlled non-household Sims to provide more direct player control.

Select Remove Control when you want the Sim to return to their ordinary gameplay status.

### Can household members become autonomous?

Yes. Select Enable Autonomous Sim Status on an eligible household member.

This enables full autonomy without removing the Sim from your household.

### Can I still control an autonomous household Sim?

Yes. The Sim remains selectable and can receive player instructions.

Select Disable Autonomous Sim Status to restore the ordinary EA autonomy settings.

### Are Better Control statuses permanent?

Temporary control is not intended to persist permanently across sessions and zone changes.

Autonomous household status is designed to persist through an external configuration file.

✛ [Core Features Guide](EN-Core)

## Optional modules

### Why are ordinary household Sims excluded from Dance Behaviour?

The optional dance system targets eligible non-household Sims and household members assigned Autonomous Sim Status.

It does not target ordinary household members or temporarily controlled non-household Sims.

✛ [Dance Behaviour Guide](EN-Dance)

### Why are there fewer pedestrians than my selected population cap?

The Passersby population cap is a soft target, not a guaranteed number of visible Sims.

EA's spawning rules, schedules, routing and available Sims still influence the result.

The Better Control population cap and EA's global NPC limit are separate settings.

✛ [Passersby — Complete User Guide](Passersby-Module-Guide)

### Is WickedWhims required to use Better Control?

No. WickedWhims is required only for its optional integration.

The core mod and the other optional modules do not require WickedWhims.

✛ [WickedWhims Integration Guide](EN-WickedWhims)

## Installation and maintenance

### Why are the Better Control interactions missing?

Check that both core files are installed, script mods are enabled and the game has been restarted.

If an optional module is missing, verify that all files required by that module are installed.

Some interactions also depend on the target Sim or object.

### Why did Better Control stop working after a game update?

Game updates may disable script mods or change internal game systems.

Check your game options and the compatibility information accompanying your Better Control release.

Do not assume that every previous mod version remains compatible.

### Will my settings survive an update?

The current implementation uses external JSON files to store certain preferences and autonomous household statuses:

- better_control_settings.json
- better_control_pnj_foyer.json

Keep backups of these files and preserve them when updating unless the release instructions specify otherwise.

Passersby settings follow different persistence rules, described in its dedicated guide.

### Can I remove an optional module without uninstalling Better Control?

Yes. Restore its normal settings in-game whenever applicable, close the game completely and remove the corresponding optional files.

Keep the two main Better Control files installed.

### How do I report a problem?

Include:

- Your game version.
- Your Better Control version.
- The optional modules installed.
- Any potentially conflicting mods.
- Steps to reproduce the problem.
- Relevant diagnostic logs or newly generated exception files, if available.

Remove personal information from logs before sharing them.

✛ [Compatibility & Troubleshooting](EN-Compatibility)

✢–✢–✢–✢–✢–✢–✢–✢–✢

Thank you for your interest in Better Control!

[← Back to Better Control](EN-Home)
