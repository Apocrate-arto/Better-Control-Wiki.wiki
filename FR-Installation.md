[🌐 Langues](Home) · [🇫🇷 Accueil](FR-Home) · [🇬🇧 English](EN-Installation) · [🇪🇸 Español](ES-Installation)

# Better Control — Guide d'installation

*Choisissez vos fonctionnalités. Jouez à votre manière.*

Better Control est un mod de gameplay modulaire pour Les Sims 4. Ses fonctionnalités principales fonctionnent indépendamment des modules comportementaux facultatifs.

Il n'est pas nécessaire d'installer tous les modules pour profiter de Better Control.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Prérequis

- Les Sims 4.
- Une version de Better Control compatible avec votre version du jeu.
- Le contenu personnalisé et les mods de script activés.
- WickedWhims, uniquement si vous souhaitez utiliser son intégration facultative.

Consultez toujours les prérequis et les informations de compatibilité accompagnant chaque version.

## Téléchargements officiels

✛ [Better Control sur Patreon](https://www.patreon.com/Apocrate/posts/better-control-156465489)

✛ [Better Control sur CurseForge](https://www.curseforge.com/sims4/mods/better-control)

La disponibilité et les conditions de compatibilité peuvent varier entre les versions publiques, les modules en accès anticipé et les versions spéciales.

## Installation du mod principal

Le mod principal comporte deux fichiers obligatoires :

```text
BetterControl.package
BetterControl.ts4script
```

1. Fermez complètement Les Sims 4.
2. Téléchargez une version compatible de Better Control.
3. Décompressez l'archive ZIP téléchargée, le cas échéant.
4. Placez les deux fichiers dans le dossier Mods du jeu.
5. Activez le contenu personnalisé et les mods de script dans les options.
6. Redémarrez complètement le jeu.

Ne décompressez pas le contenu du fichier `.ts4script` lui-même.

## Localiser le dossier Mods

### Windows

```text
Documents/Electronic Arts/The Sims 4/Mods/
```

Si votre dossier Documents est géré par OneDrive, son emplacement réel peut être différent.

### macOS

```text
~/Documents/Electronic Arts/The Sims 4/Mods/
```

### Linux — Steam Proton

Lorsque le jeu fonctionne avec Steam Proton, le dossier Mods se trouve dans le préfixe de compatibilité du jeu.

L'identifiant Steam des Sims 4 est `1222670`.

Exemple de chemin d'installation :

```text
~/.steam/debian-installation/steamapps/compatdata/1222670/pfx/drive_c/users/steamuser/Documents/Electronic Arts/The Sims 4/Mods/
```

Le chemin exact dépend de votre bibliothèque Steam et de votre installation Proton.

## Organisation recommandée des fichiers

Placez Better Control dans un seul sous-dossier dédié :

```text
Mods/
├── Resource.cfg
└── BetterControl/
    ├── BetterControl.package
    └── BetterControl.ts4script
```

Les mods de script ne doivent pas être placés à plus d'un niveau de sous-dossier dans le dossier Mods.

Évitez les sous-dossiers imbriqués inutilement.

## Modules comportementaux facultatifs

Tous les modules facultatifs nécessitent une version compatible du mod principal Better Control.

Installez uniquement les modules souhaités et disponibles pour la version choisie.

| Module | Fichiers nécessaires | Dépendance supplémentaire |
| --- | --- | --- |
| Dance Behaviour | `BetterControl_Behaviour_Dance.package` | Aucune |
| Passersby Behaviour | `BetterControl_Behaviour_Passersby.package` et `BetterControl_Behaviour_Passersby.ts4script` | Aucune |
| Intégration WickedWhims | `BetterControl_Behaviour_WickedWhims.package` | WickedWhims |

### Dance Behaviour — Comportement danse

✛ [Comportement danse — Guide complet](FR-Dance)

Placez le package facultatif aux côtés des fichiers principaux.

Sa configuration est accessible depuis les portes et portails compatibles en mode Vie.

### Passersby Behaviour — Comportement des passants

Installez les deux fichiers Passersby ensemble.

N'installez pas le package sans son script correspondant.

Ne combinez pas le module Passersby séparé avec une ancienne version de Better Control intégrant déjà ce système.

✛ [Passants — Guide complet](FR-Passersby)

### Intégration WickedWhims

✛ [Intégration WickedWhims — Guide complet](FR-WickedWhims)

Installez le package facultatif uniquement si WickedWhims est installé.

Cette intégration est expérimentale dans les versions identifiées comme telles. Consultez toujours la version de WickedWhims prise en charge dans les notes de publication correspondantes.

## Exemple d'installation complète

Si des versions compatibles de tous les modules sont disponibles et que vous souhaitez les utiliser ensemble :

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

WickedWhims doit également être installé séparément pour utiliser son intégration.

Cet exemple décrit l'organisation modulaire des fichiers. Il ne garantit pas que tous les modules soient publiquement disponibles ou compatibles avec toutes les versions.

## Mettre à jour Better Control

1. Sauvegardez vos parties.
2. Fermez complètement le jeu.
3. Identifiez les fichiers Better Control présents dans votre dossier Mods.
4. Retirez les anciennes versions des fichiers que vous remplacez.
5. Installez les nouveaux fichiers compatibles.
6. Vérifiez si vos modules facultatifs nécessitent également une mise à jour.
7. Supprimez `localthumbcache.package` du dossier utilisateur du jeu.
8. Redémarrez le jeu et testez les fonctionnalités principales.

Ne conservez pas plusieurs versions d'un même script ou package.

Ne remplacez jamais les fichiers d'un mod pendant que le jeu est en cours d'exécution.

## Versions standard et Debug

Certaines publications peuvent proposer une version Debug spécialement destinée au diagnostic.

La version Debug peut générer des informations supplémentaires dans :

```text
Mods/better_control.log
```

Utilisez uniquement la version indiquée dans les instructions de publication.

N'installez pas simultanément deux versions standard et Debug du mod principal.

## Vérifier l'installation

Dans les options du jeu, vérifiez que le contenu personnalisé et les mods de script sont activés.

Après le redémarrage, passez en mode Vie et effectuez les vérifications suivantes :

| Fonctionnalité | Emplacement |
| --- | --- |
| Contrôle temporaire | Menu Actions d'un Sim extérieur au foyer admissible |
| Autonomie du foyer | Menu Actions d'un membre du foyer admissible |
| Comportement danse | Porte ou portail |
| Comportement des passants | Luminaire du terrain actif |
| Intégration WickedWhims | Canapé, avec l'intégration et WickedWhims installés |

Les interactions facultatives ne sont pas censées apparaître lorsque les fichiers nécessaires sont absents.

Certaines interactions dépendent également de l'état du jeu et de la cible sélectionnée.

## Retirer des modules facultatifs

Avant de retirer un module, restaurez ses réglages normaux en jeu lorsque cela est applicable.

Pour Passersby, sélectionnez le mode 1 et désactivez le rassemblement des PNJ.

Fermez complètement le jeu avant de retirer les fichiers correspondants.

Retirez toujours les deux fichiers Passersby ensemble.

Les fichiers principaux de Better Control peuvent rester installés.

## Désinstaller Better Control

Pour une désinstallation propre :

1. Libérez les Sims extérieurs temporairement contrôlés.
2. Retirez le statut Sim autonome des membres du foyer concernés.
3. Restaurez les réglages par défaut des modules facultatifs installés.
4. Sauvegardez la partie et fermez complètement le jeu.
5. Retirez les fichiers Better Control et ses modules facultatifs.
6. Supprimez `localthumbcache.package`.
7. Redémarrez le jeu.

Conservez une sauvegarde de vos parties avant de désinstaller un mod de script.

## Dépannage

Si Better Control ne semble pas fonctionner :

- Vérifiez la présence des deux fichiers principaux obligatoires.
- Vérifiez que les mods de script sont activés.
- Vérifiez que les scripts ne sont pas placés dans plusieurs sous-dossiers imbriqués.
- Retirez les doublons et les versions obsolètes.
- Vérifiez la compatibilité des modules installés.
- Vérifiez que le jeu utilise bien le dossier Mods que vous avez modifié.
- Testez Better Control sans ses modules facultatifs pour isoler le problème.

Pour signaler un problème, précisez la version du jeu, la version de Better Control, les modules installés et les étapes permettant de reproduire le problème.

✢–✢–✢–✢–✢–✢–✢–✢–✢

[← Retour à Better Control](FR-Home) · [🌐 Choisir une langue](Home)
