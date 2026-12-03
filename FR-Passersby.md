[🌐 Langues](Home) · [🇫🇷 Accueil](FR-Home) · [🇬🇧 English](Passersby-Module-Guide) · [🇪🇸 Español](ES-Passersby)

# Better Control — Passants

> **Module comportemental facultatif pour Les Sims 4**
>
> Guide d'utilisation du système **Passersby**, incluant la fonctionnalité de rassemblement des PNJ.
>
> Ce module nécessite **Better Control** et ne remplace pas le mod principal.

Better Control — Passersby vous permet d'ajuster l'activité des PNJ dans les espaces publics du quartier (Open Streets), d'utiliser les profils de passants d'autres quartiers et, facultativement, de demander aux PNJ déjà présents de se rassembler à un endroit de votre choix.

Le système s'appuie sur les calendriers de passants, les situations, les règles d'apparition et les mécanismes de déplacement natifs d'EA/Maxis, plutôt que de téléporter des foules.

**Important :** les fichiers utilisent le nom **Passersby**, mais le menu anglais en jeu est intitulé **Better Control — Walkbys**, tandis que le menu français est intitulé **Better Control — Passants**. Ces noms désignent le même module.

## Sommaire

- [Installation](#installation)
- [Accéder au menu en jeu](#menu)
- [Comprendre les trois modes](#modes)
- [Densité, plafond de population et limite EA](#population)
- [Configurations recommandées](#configurations)
- [Rassembler des PNJ à un endroit choisi](#rassemblement)
- [Commandes console](#commandes)
- [Diagnostics et interprétation des données](#diagnostics)
- [Dépannage](#depannage)
- [Précautions, compatibilité et désinstallation](#compatibilite)

---

<a name="installation"></a>

## Installation

**Fichiers nécessaires :**

```text
Mods/
├── BetterControl.package
├── BetterControl.ts4script
├── BetterControl_Behaviour_Passersby.package
└── BetterControl_Behaviour_Passersby.ts4script
```

1. Installez d'abord une version compatible du mod principal **Better Control**.
2. Placez les deux fichiers Passersby dans le dossier `Mods` des Sims 4, directement ou dans un seul sous-dossier. Ne décompressez pas le fichier `.ts4script`.
3. Dans les options du jeu, rubrique **Autres**, activez le contenu personnalisé, les mods et les modifications de script si nécessaire.
4. Redémarrez complètement le jeu.

Pour effectuer une mise à jour propre, vous pouvez supprimer le fichier `localthumbcache.package` du dossier utilisateur des Sims 4 lorsque le jeu est fermé.

Le module est facultatif. En l'absence de ses deux fichiers, le mod principal Better Control est conçu pour continuer à fonctionner, tandis que les menus et commandes Passersby restent indisponibles.

---

<a name="menu"></a>

## Accéder au menu en jeu

En **mode Vie**, cliquez sur une lampe ou un autre luminaire situé sur le terrain actif.

Recherchez le menu **Better Control — Passants**.

Ces commandes ne modifient pas l'éclairage et ne demandent pas à votre Sim de se déplacer jusqu'au luminaire.

Le menu propose les réglages suivants :

| Sous-menu | Fonction |
| --- | --- |
| Mode 1 — Calendrier EA | Activer le mode 1. |
| Mode 2 — Quartiers aléatoires | Activer le mode 2. |
| Mode 3 — Foules forcées | Activer le mode 3. |
| Densité | ×1, ×2, ×3, ×5, ×8 ou ×10, selon le mode actif. |
| Plafond et limite EA | Objectifs de 25, 35, 50, 70 ou 90 Sims ; augmentation ou restauration du plafond EA. |
| Outils et diagnostics | Demander un cycle, enregistrer les diagnostics, activer ou désactiver le rassemblement des PNJ. |

La version décrite dans ce guide comporte **20 actions sur les luminaires**.

Lorsque le rassemblement est activé, une action supplémentaire devient disponible en cliquant sur le sol. Elle permet de rassembler les PNJ à cet endroit.

Certaines options peuvent être indisponibles selon le mode actif ou leur état actuel.

Par exemple, l'augmentation du plafond EA est réservée aux modes 2 et 3.

---

<a name="modes"></a>

## Comprendre les trois modes

### Mode 1 — Calendrier EA

Il s'agit du mode par défaut et du mode le plus conservateur.

Le profil original de passants du quartier et les activités programmées par EA restent prioritaires.

La densité peut être ajustée entre ×1 et ×3. Le module applique uniquement un petit bonus temporaire aux créneaux admissibles du calendrier EA.

Il ne peut pas créer une foule lorsque le calendrier ne prévoit aucune activité.

Le multiplicateur par défaut est ×1.

Sélectionner le mode 1 permet également de :

- Restaurer le profil original de passants.
- Restaurer le plafond de PNJ modifié par Better Control.
- Réinitialiser la densité à ×1.
- Réinitialiser l'objectif Better Control à 25 Sims.

Les PNJ et situations déjà présents ne disparaissent pas nécessairement immédiatement.

**Recommandé pour :** le gameplay quotidien, les vérifications de compatibilité et le retour à un fonctionnement proche du jeu original.

### Mode 2 — Quartiers aléatoires

Ce mode sélectionne des profils de passants provenant d'autres quartiers, en excluant le quartier actuel.

Il conserve le calendrier programmé par EA et utilise les évaluations ambiantes normales du jeu pour demander des situations de passants, avec un facteur de densité compris entre ×1 et ×10.

Le mode 2 n'est pas un mode d'apparition forcée.

Si le profil sélectionné ou le créneau horaire ne prévoit aucun passant, les rues peuvent rester calmes, même avec une densité ×10.

La variété et le nombre de profils disponibles dépendent du monde actuel et des contenus installés.

**Recommandé pour :** diversifier les Sims apparaissant dans le quartier sans provoquer volontairement des vagues de nouveaux PNJ.

### Mode 3 — Foules forcées

Le mode 3 utilise le même système de quartiers aléatoires que le mode 2, auquel s'ajoutent des demandes supplémentaires de situations de passants compatibles avec les systèmes EA.

Un premier cycle est demandé immédiatement, puis de nouveaux cycles sont tentés environ toutes les **10 minutes Sim**.

Le nombre maximal de nouvelles demandes de situations dépend de la densité.

| Densité | Nouvelles situations maximales par cycle |
| --- | ---: |
| ×1 | 1 |
| ×2 | 2 |
| ×3 | 3 |
| ×5 | 5 |
| ×8 ou ×10 | 6 |

Ces valeurs représentent des limites de demandes, et non un nombre garanti de Sims arrivant dans le quartier.

EA peut retarder ou refuser le recrutement de Sims.

Le système suspend également les nouvelles demandes lorsque sa file d'attente est trop importante ou que son objectif de population est presque atteint.

Les critères d'admissibilité, les contraintes de déplacement et les limites de population d'EA restent applicables.

Des limites de sécurité internes propres à chaque zone restreignent aussi les tentatives de création excessives.

**Recommandé pour :** les espaces publics animés, les expérimentations de foule et les captures d'écran.

---

<a name="population"></a>

## Densité, plafond de population et limite EA

Il est important de distinguer les quatre réglages suivants.

| Réglage | Fonction |
| --- | --- |
| Mode | Détermine le système utilisé pour gérer les passants. |
| Densité (×1 à ×10) | Détermine l'intensité des demandes, et non un nombre fixe de Sims visibles. Le mode 1 est limité à ×3. |
| Plafond Better Control (25/35/50/70/90) | Objectif souple de population totale instanciée pris en compte lors des nouvelles demandes de Better Control. Inclut les Sims créés par EA. Ce n'est pas une limite stricte du moteur et aucun Sim n'est supprimé automatiquement. |
| Augmentation du plafond EA | Demande séparément au Sim Spawner d'EA de relever sa limite globale souple de PNJ. Désactivée par défaut et disponible uniquement dans les modes 2 et 3. |

**Important :** sélectionner un plafond Better Control de 90 Sims n'augmente pas automatiquement la limite d'apparition des PNJ imposée par EA.

Pour permettre une population sensiblement plus importante :

1. Sélectionnez le mode 2 ou 3.
2. Choisissez le plafond Better Control souhaité.
3. Activez explicitement l'augmentation du plafond EA pour l'ensemble des PNJ.

Cette option affecte la limite globale des PNJ, et pas uniquement les passants.

Le plafond effectif peut être inférieur à la valeur demandée, car EA applique ses propres ajustements.

Par exemple, lors d'un test avec un foyer de quatre Sims, un plafond demandé de 90 a produit une limite effective de 86 PNJ.

Cet exemple provient d'une observation et ne constitue pas une garantie universelle.

Augmenter la limite des PNJ peut accroître la charge du processeur, les difficultés de déplacement et les ralentissements de simulation.

Cela ne garantit pas que la population souhaitée apparaisse immédiatement, ni que tous les Sims instanciés soient visibles dans la rue.

---

<a name="configurations"></a>

## Configurations recommandées

### Configuration A — Comportement original EA

Sélectionnez le mode 1 depuis le menu d'un luminaire ou utilisez les commandes suivantes :

```text
better_control.passants.mode 1
better_control.passants.densite.etat
```

Le mode 1 réinitialise la densité à ×1 et restaure le plafond EA modifié par Better Control.

### Configuration B — Quartier diversifié

```text
better_control.passants.mode 2
better_control.passants.densite 2
better_control.passants.plafond 35
better_control.passants.limite_ea 1
better_control.passants.densite.etat
```

EA continue de déterminer les moments appropriés pour faire apparaître des passants.

Cette configuration ne garantit pas que les rues soient remplies de Sims.

### Configuration C — Une rue plus animée

Point de départ recommandé pour le mode 3.

```text
better_control.passants.mode 3
better_control.passants.densite 3
better_control.passants.plafond 35
better_control.passants.limite_ea 1
better_control.passants.population
```

Laissez le jeu fonctionner pendant un moment et observez la population ainsi que les performances avant d'augmenter la densité ou le plafond.

### Configuration D — Test de forte densité

Configuration expérimentale.

```text
better_control.passants.mode 3
better_control.passants.densite 10
better_control.passants.plafond 90
better_control.passants.limite_ea 1
better_control.passants.population
```

**Cette configuration n'est pas recommandée pour le gameplay quotidien.**

Même à ×10, le système demande au maximum six nouvelles situations par cycle.

Un plafond de 90 représente un objectif supérieur et non une commande d'apparition instantanée.

---

<a name="rassemblement"></a>

## Rassembler des PNJ à un endroit choisi

Le rassemblement des PNJ est une fonctionnalité distincte, qui doit être activée volontairement.

Elle ne nécessite aucun mode particulier de gestion de la population.

### Utilisation

1. En mode Vie, cliquez sur un luminaire situé sur le terrain actif.
2. Ouvrez le menu **Better Control — Passants**, puis les outils et diagnostics.
3. Activez le rassemblement des PNJ.
4. Cliquez sur une zone de sol suffisamment dégagée et accessible.
5. Sélectionnez l'action permettant de rassembler les PNJ à cet endroit.
6. Observez les PNJ à proximité tenter de rejoindre différentes positions autour du point choisi.
7. Lorsque vous avez terminé, désactivez le rassemblement depuis le menu du luminaire.

### Fonctionnement

Le système envoie des interactions natives EA **Aller ici** aux PNJ admissibles déjà instanciés.

Il ne crée pas de nouveaux Sims et ne téléporte personne.

Sont notamment exclus :

- Les Sims du foyer actif.
- Les Sims temporairement contrôlés par Better Control.
- Les autres Sims ne répondant pas aux critères d'admissibilité.

Le maximum prévu est de 90 PNJ par ordre de rassemblement.

### Limitations

Une demande acceptée dans la file d'interactions ne signifie pas que le Sim est effectivement arrivé à destination.

Un Sim peut être occupé, incapable de trouver un chemin ou bloqué par le terrain.

Rassembler de nombreux Sims dans un espace étroit ou répéter les commandes trop rapidement peut augmenter le nombre de refus.

Le rassemblement est désactivé par défaut et réinitialisé lors d'un changement de zone active.

Son activation n'est pas enregistrée de manière permanente dans la sauvegarde.

---

<a name="commandes"></a>

## Commandes console

Sur PC, ouvrez la console avec **Ctrl + Maj + C**.

Les commandes sont identiques dans toutes les langues et permettent également d'effectuer des tests sans luminaire.

| Commande | Fonction |
| --- | --- |
| `better_control.passants.mode 1` | Calendrier EA et restauration des réglages natifs modifiés par Better Control. |
| `better_control.passants.mode 2` | Profils aléatoires et évaluations ambiantes normales d'EA. |
| `better_control.passants.mode 3` | Profils aléatoires et cycles de situations forcées. |
| `better_control.passants.densite 3` | Modifier la densité : 1 à 3 en mode 1, 1 à 10 en modes 2 et 3. |
| `better_control.passants.plafond 35` | Modifier l'objectif souple de population Better Control (10 à 90, modes 2 et 3). |
| `better_control.passants.limite_ea 1` | Activer l'augmentation du plafond global de PNJ d'EA (modes 2 et 3). |
| `better_control.passants.limite_ea 0` | Restaurer la limite EA précédemment modifiée par Better Control. |
| `better_control.passants.profils` | Afficher les profils de passants disponibles provenant d'autres quartiers. |
| `better_control.passants.densite.etat` | Afficher les réglages actuels et les compteurs détaillés de situations. |
| `better_control.passants.densite.rafraichir` | Demander une évaluation ou un cycle supplémentaire ; trois rafraîchissements manuels maximum par zone. |
| `better_control.passants.population` | Produire un audit non invasif de la population et du système EA Bouncer. |
| `better_control.passants.rassemblement.etat` | Afficher l'état du rassemblement, les PNJ admissibles, la disponibilité de l'interaction Aller ici, les résultats du dernier ordre et l'injection de l'interaction sur le sol. |

L'activation et la désactivation du rassemblement s'effectuent depuis le menu des luminaires.

La commande `better_control.passants.rassemblement.etat` sert uniquement au diagnostic.

---

<a name="diagnostics"></a>

## Diagnostics et interprétation des données

Utilisez ces deux commandes après avoir modifié vos réglages :

```text
better_control.passants.densite.etat
better_control.passants.population
```

### Version Debug et journaux de diagnostic

La version Debug de Better Control fournit des informations supplémentaires permettant d'analyser :

- Les problèmes de gameplay.
- Le comportement des PNJ.
- La gestion de la population.
- Les conflits potentiels avec d'autres mods.

Cette version génère un fichier journal dans le dossier utilisateur des Sims 4 :

`Mods/better_control.log`

La version standard ne génère pas ce journal de diagnostic.

Consultez les publications officielles de Better Control pour connaître la disponibilité de la version Debug.

L'action d'enregistrement des diagnostics, accessible depuis les luminaires, écrit les réglages actuels de Passersby dans ce journal.

La commande `better_control.passants.population` fournit un audit plus détaillé de la population et du système de recrutement EA Bouncer.

Lors du signalement d'un problème, il pourra vous être demandé d'installer la version Debug et de transmettre les lignes pertinentes du journal.

### Interprétation du journal

| Champ du journal | Signification |
| --- | --- |
| `Sims instancies` | Sims instanciés dans la zone active, et non uniquement les passants. |
| `hors lot actif` | Sims instanciés en dehors du terrain actif ; cela ne prouve pas qu'ils sont visibles dans la rue. |
| `plafond NPC effectif` | Limite souple actuelle de PNJ appliquée par EA. |
| `override None / override 90` | Aucune modification active / valeur de remplacement demandée. |
| `hausse BC active` | L'augmentation du plafond EA par Better Control est actuellement active. |
| `SPAWN_REQUESTED` | Demandes de situations forcées concernées, en attente d'apparition. |
| `FULFILLED` | Demandes concernées satisfaites par le Bouncer ; ce n'est ni la population totale ni un compteur cumulatif depuis le début de la partie. |
| `Situations ... sans Sim` | Situations actives sans Sim assigné au moment de l'audit. |
| `demandes acceptees / refusees` | Ordres de rassemblement acceptés ou refusés, et non arrivées confirmées. |

### Linux / Steam Proton — Localiser et suivre le journal

```bash
BASE="$HOME/.steam/debian-installation/steamapps/compatdata/1222670/pfx/drive_c/users/steamuser/Documents/Electronic Arts"

LOG=$(find "$BASE" -type f -path '*/Mods/better_control.log' -printf '%T@ %p\n' | sort -nr | head -n 1 | cut -d' ' -f2-)

if [ -f "$LOG" ]; then
    echo "$LOG"
    tail -n 50 -F "$LOG"
else
    echo 'Journal Better Control introuvable.'
fi
```

Cette méthode utilisant `find` prend en charge les variations du nom du dossier utilisateur des Sims 4, notamment les espaces insécables.

Si votre installation Steam utilise un autre emplacement, adaptez la variable `BASE`.

Sur les autres systèmes d'exploitation, localisez le dossier utilisateur `Mods` du jeu et ouvrez le fichier `better_control.log`.

---

<a name="depannage"></a>

## Dépannage

| Problème | Vérification ou solution |
| --- | --- |
| Le menu Passersby est absent. | Vérifiez la présence du mod principal et des deux fichiers facultatifs, l'activation des mods de script, le redémarrage du jeu et l'utilisation d'un luminaire situé sur le terrain actif. |
| Les boutons ou sous-menus sont vides. | Le fichier `.package` doit contenir les chaînes de traduction. Remplacez le package incomplet ou obsolète par la version correspondante, retirez les doublons et supprimez `localthumbcache.package` lorsque le jeu est fermé. |
| Le plafond est réglé à 90, mais seulement environ 16 PNJ apparaissent. | Vérifiez `limite_ea 1` et les champs `override` et `plafond NPC effectif`. Le plafond Better Control seul ne modifie pas la limite EA. |
| Le mode 2 reste calme. | Ce mode respecte les évaluations ambiantes d'EA et peut rester inactif pendant certains créneaux. Essayez le mode 3 si vous souhaitez davantage d'activité. |
| Le mode 3 crée des situations, mais aucun Sim n'arrive immédiatement. | Le Bouncer d'EA peut être encore en cours de recrutement. Vérifiez `SPAWN_REQUESTED`, `FULFILLED`, le plafond effectif et la limite des demandes en attente. |
| L'action de rassemblement sur le sol est absente. | Activez d'abord le rassemblement depuis un luminaire. Vérifiez ensuite `better_control.passants.rassemblement.etat`. |
| Certains PNJ refusent de se rassembler. | Choisissez un espace plus dégagé, laissez les ordres précédents se terminer et réduisez la taille de la foule. Un refus ne signifie pas nécessairement que le mod rencontre une erreur. |
| Un message précoce indique que le tuning du terrain n'est pas chargé. | Le gestionnaire peut être indisponible au début du chargement. Vérifiez si l'interaction est ensuite injectée et utilisable. Dans le cas contraire, vérifiez le package et transmettez le journal complet. |
| Les performances diminuent. | Réduisez la densité et le plafond, désactivez l'augmentation de la limite EA si nécessaire et revenez au mode 1. |

Pour signaler un problème, veuillez préciser :

- La version du jeu.
- La version de Better Control.
- La version du module Passersby.
- Le mode, la densité et le plafond utilisés.
- Le résultat de l'audit de population.
- Les lignes pertinentes de `better_control.log`.
- Tout nouveau fichier `lastException.txt` généré pendant la même session.

---

<a name="compatibilite"></a>

## Précautions, compatibilité et désinstallation

- **Module facultatif :** Passersby nécessite le mod principal Better Control.
- **Systèmes EA conservés :** les règles d'apparition, les critères des situations, les déplacements, les calendriers et la disponibilité des Sims influencent les résultats.
- **Objectifs souples :** les valeurs élevées demandent davantage d'activité, mais ne garantissent pas la présence d'exactement 35, 50 ou 90 Sims.
- **Augmentation globale volontaire :** relever le plafond EA peut affecter d'autres activités de PNJ et entrer en conflit avec des mods modifiant les mêmes limites ou les systèmes de passants.
- **Réglages propres à la session et à la zone :** lors de l'initialisation d'une nouvelle zone, le module revient au mode 1, à une densité ×1, à un objectif de 25 Sims et à l'absence d'augmentation du plafond EA par Better Control. Le rassemblement est également réinitialisé.

### Désinstallation propre

1. En jeu, sélectionnez le mode 1.
2. Désactivez le rassemblement des PNJ.
3. Fermez complètement Les Sims 4.
4. Supprimez les deux fichiers du module :

```text
BetterControl_Behaviour_Passersby.package
BetterControl_Behaviour_Passersby.ts4script
```

Conservez les fichiers principaux de Better Control si vous souhaitez continuer à utiliser ses fonctionnalités.

---

> **Conseil :** pour le gameplay quotidien, commencez avec le mode 2 ×2 ou le mode 3 ×2 à ×3, et un plafond de 35 Sims. Augmentez progressivement les valeurs en surveillant la population réelle et les performances de simulation.

---

[← Retour à Better Control](FR-Home) · [🌐 Choisir une langue](Home)
