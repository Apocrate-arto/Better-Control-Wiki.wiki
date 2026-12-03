[🌐 Langues](Home) · [🇫🇷 Accueil](FR-Home) · [🇬🇧 English](EN-Compatibility) · [🇪🇸 Español](ES-Compatibility)

# Better Control — Compatibilité et dépannage

*Préserver l'esprit des Sims 4 tout en élargissant ses possibilités.*

Better Control est conçu pour fonctionner autant que possible avec les systèmes natifs d'EA/Maxis.

Cependant, aucun mod de script ne peut garantir sa compatibilité avec toutes les mises à jour du jeu, extensions ou modifications tierces.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Compatibilité avec le jeu

Consultez toujours les informations de compatibilité accompagnant votre version de Better Control.

Après une mise à jour importante du jeu :

1. Sauvegardez vos parties et les fichiers de configuration du mod.
2. Vérifiez si Better Control a été déclaré compatible.
3. Vérifiez si vos modules facultatifs nécessitent une mise à jour.
4. Vérifiez que le contenu personnalisé et les mods de script sont toujours activés.
5. Testez le mod dans une partie de test distincte avant de retrouver un foyer important.

Les extensions peuvent apporter des possibilités de gameplay supplémentaires, mais Better Control ne débloque pas les contenus que vous ne possédez pas.

## Compatibilité avec les autres mods

Better Control modifie certains aspects de la sélection des Sims, de l'autonomie, des permissions de visite et des comportements facultatifs.

Les mods intervenant sur les mêmes systèmes peuvent interagir avec Better Control.

| Catégorie de mods | Interaction potentielle |
| --- | --- |
| Sélection et contrôle des Sims | Gestion concurrente des Sims sélectionnables. |
| Gestion des foyers | Différences dans la gestion de l'appartenance au foyer ou de la sélection. |
| Modifications de l'autonomie | Réglages d'autonomie ou priorités d'interaction concurrents. |
| Permissions de visite et portes | Règles d'accès résidentiel contradictoires. |
| Modification de la population des PNJ | Limites de population ou règles d'apparition concurrentes. |
| Modification des passants | Conflits possibles avec Passersby. |
| Modification de la danse | Buffs ou priorités d'interaction de danse concurrents. |
| Intégrations WickedWhims | Modifications concurrentes des réglages natifs de WickedWhims. |

Il s'agit de catégories de conflits potentiels et non d'une liste de mods dont l'incompatibilité est confirmée.

## Control Any Sim et Control Any Sim — Reborn

Better Control et Control Any Sim proposent des fonctionnalités de gameplay apparentées.

Je recommande d'utiliser soit Better Control, soit Control Any Sim / Control Any Sim — Reborn, plutôt que de les installer simultanément.

Retirez l'ancien mod de contrôle conformément à ses propres instructions de désinstallation avant d'en changer.

## Modules facultatifs

Chaque module facultatif possède ses propres prérequis et limitations.

- [Comportement danse](FR-Dance)
- [Comportement des passants](FR-Passersby)
- [Intégration WickedWhims](FR-WickedWhims)

Ne combinez pas l'extension Passersby indépendante avec une ancienne version de Better Control intégrant déjà le système Passersby.

Utilisez les fichiers compatibles correspondant à la version souhaitée.

## Limitations de gameplay connues

Un Sim extérieur temporairement contrôlé reste membre de son foyer d'origine.

Certaines interactions natives peuvent donc continuer à dépendre de l'appartenance réelle au foyer.

Les limitations possibles concernent notamment :

- Certaines interactions de cuisine, de fabrication ou avec des objets.
- Les restrictions d'accès résidentiel.
- Les situations spéciales et responsabilités des PNJ.
- Les voyages et changements de zone.
- Les éléments d'interface dépendant de l'appartenance native au foyer.

Better Control comporte des adaptations ciblées pour certaines interactions, mais ne cherche pas à remplacer tous les systèmes du jeu liés aux foyers.

L'autonomie complète reste également soumise aux tests d'interaction et aux restrictions de gameplay d'EA.

✛ [Comprendre le contrôle et l'autonomie des Sims](FR-Core)

## Problèmes d'installation

| Problème | Vérification ou solution |
| --- | --- |
| Les interactions Better Control sont absentes | Vérifiez les deux fichiers principaux et activez les mods de script. |
| Le mod est répertorié mais ne fonctionne pas | Vérifiez la profondeur des dossiers, les doublons et la compatibilité avec le jeu. |
| Un menu facultatif est absent | Vérifiez ses fichiers nécessaires et l'objet sélectionné. |
| Les noms des interactions sont vides | Vérifiez le package correspondant et ses ressources de traduction. |
| Certaines interactions sont en anglais | La couverture des traductions peut varier selon le module et la version. |
| Des problèmes apparaissent après une mise à jour | Recherchez les fichiers obsolètes et les modules incompatibles. |

✛ [Guide d'installation complet](FR-Installation)

## Isoler un conflit entre mods

Utilisez une partie de test distincte lorsque cela est possible.

1. Sauvegardez vos parties, votre dossier Mods et vos fichiers de configuration.
2. Fermez le jeu.
3. Déplacez temporairement les autres mods dans un dossier extérieur au dossier Mods du jeu.
4. Conservez les deux fichiers principaux de Better Control.
5. Supprimez localthumbcache.package du dossier utilisateur du jeu.
6. Lancez le jeu et reproduisez le problème.
7. Testez individuellement les modules facultatifs de Better Control.
8. Restaurez progressivement vos autres mods et recommencez les tests.

Pour les grandes collections de mods, la méthode de test 50/50 peut faciliter l'identification des fichiers conflictuels.

N'écrasez pas une sauvegarde importante pendant des tests effectués sans certains contenus personnalisés ou mods de gameplay.

## Fichiers de configuration

Better Control peut générer les fichiers suivants :

| Fichier | Fonction |
| --- | --- |
| better_control_settings.json | Enregistre les préférences du mod. |
| better_control_pnj_foyer.json | Enregistre les statuts autonomes des Sims du foyer. |
| better_control.log | Informations de diagnostic lorsque la journalisation est activée. |

Ces fichiers sont distincts des sauvegardes natives du jeu.

Conservez une copie des fichiers JSON si vous souhaitez préserver vos préférences Better Control et les statuts autonomes de vos Sims.

Ne les supprimez pas lors d'un nettoyage habituel du cache.

## Versions Debug et journaux de diagnostic

Certaines publications peuvent proposer une version Debug contenant des informations de diagnostic supplémentaires.

Lorsque la journalisation est activée, recherchez :

`better_control.log`

Le journal se trouve normalement dans le dossier Mods ou à l'emplacement correspondant au mod.

La disponibilité et le niveau de détail des journaux dépendent de la version installée et de sa configuration de journalisation.

N'installez pas simultanément des versions standard et Debug du mod principal.

Consultez les instructions de publication si une version Debug est demandée pour le dépannage.

## Signaler un bug

Un rapport de bug utile doit comporter :

- La version exacte du jeu.
- La version de Better Control.
- Les modules Better Control installés et leurs versions.
- La version de WickedWhims, si nécessaire.
- Le système d'exploitation.
- Une description du problème.
- Les étapes permettant de le reproduire.
- Le résultat attendu et le résultat obtenu.
- La persistance éventuelle du problème sans les autres mods.
- Les lignes pertinentes de better_control.log, si disponibles.
- Un nouveau fichier lastException.txt généré pendant la session concernée, si disponible.

Des captures d'écran peuvent également faciliter l'identification des problèmes d'interface.

Retirez les informations personnelles des fichiers de diagnostic avant de les partager publiquement.

## Où signaler un problème ?

✛ [Better Control sur Patreon](https://www.patreon.com/Apocrate/posts/better-control-156465489)

✛ [Better Control sur CurseForge](https://www.curseforge.com/sims4/mods/better-control)

Les retours de la communauté contribuent à améliorer Better Control et à identifier les problèmes qui ne se manifestent pas dans tous les environnements de jeu.

Merci de prendre le temps de signaler les problèmes reproductibles !

✢–✢–✢–✢–✢–✢–✢–✢–✢

*Plus de liberté. Plus d'immersion. Votre monde, à votre manière.*
