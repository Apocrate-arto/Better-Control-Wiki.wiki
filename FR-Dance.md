[🌐 Langues](Home) · [🇫🇷 Accueil](FR-Home) · [🇬🇧 English](EN-Dance) · [🇪🇸 Español](ES-Dance)

# Better Control — Comportement danse

*Apportez du rythme et de la spontanéité au monde de vos Sims.*

> **Module comportemental facultatif pour Les Sims 4**
>
> Nécessite le mod principal Better Control.

Dance Behaviour encourage les Sims admissibles à danser spontanément, apportant davantage d'animation aux fêtes, aux boîtes de nuit, aux lieux publics et à la vie quotidienne du quartier.

Le module s'appuie sur les interactions de danse existantes d'EA/Maxis plutôt que d'introduire des animations de danse personnalisées.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Installation

Installez une version compatible de Better Control ainsi que le fichier facultatif suivant :

`BetterControl_Behaviour_Dance.package`

Placez le package aux côtés des fichiers principaux de Better Control.

✛ [Guide d'installation complet](FR-Installation)

## Quels Sims sont concernés ?

| Statut du Sim | Comportement danse |
| --- | --- |
| Sim extérieur ordinaire | Admissible |
| Sim autonome du foyer | Admissible |
| Sim extérieur temporairement contrôlé | Exclu |
| Sim ordinaire du foyer | Exclu |

Le module respecte la distinction entre les membres ordinaires du foyer, les Sims autonomes du foyer et les Sims temporairement contrôlés.

✛ [Comprendre le contrôle et l'autonomie des Sims](FR-Core)

## Activer le comportement danse

1. Passez en mode Vie.
2. Cliquez sur une porte, un portail ou une arche compatible.
3. Sélectionnez **Activer comportement danse**.
4. Choisissez l'intensité souhaitée.

Le réglage s'applique globalement aux Sims admissibles, et pas uniquement aux Sims proches de l'objet sélectionné.

Le comportement est désactivé par défaut lorsqu'aucun réglage antérieur n'existe.

## Réglages d'intensité

Quatre niveaux d'intensité sont disponibles.

| Interaction en jeu | Filtre de probabilité interne | Intervalle minimal après une demande réussie | Taille maximale de la file avant une demande |
| --- | ---: | ---: | ---: |
| Paramétrer danse : Faible | 25% | 45 secondes | 0 |
| Paramétrer danse : Normal | 45% | 30 secondes | 1 |
| Paramétrer danse : Fort | 75% | 20 secondes | 1 |
| Paramétrer danse : Extrême | 100% | 12 secondes | 2 |

Normal est l'intensité initiale lorsqu'aucun réglage antérieur n'existe.

Les probabilités correspondent à un filtre aléatoire interne, et non au pourcentage de Sims qui danseront.

Les intervalles sont calculés en secondes réelles, et non en minutes Sim.

Une demande d'interaction réussie ne garantit pas que le Sim commence immédiatement à danser.

### Choisir une intensité

- **Faible :** danses occasionnelles avec moins de demandes d'interactions scriptées.
- **Normal :** un point de départ équilibré pour le gameplay quotidien.
- **Fort :** des demandes plus fréquentes, adaptées aux fêtes et aux lieux animés.
- **Extrême :** le réglage le plus insistant, destiné aux scènes particulièrement dynamiques et aux expérimentations.

## Fonctionnement

Le module associe un buff de gameplay invisible à des demandes supplémentaires d'interactions de danse existantes.

Il recherche les interactions compatibles proposées par les objets de la zone actuelle et vérifie leur disponibilité.

Les possibilités dépendent des objets, des contenus du jeu et des interactions disponibles.

Le système tente d'éviter les Sims qui dansent déjà, dont la file d'interactions est trop remplie ou dont certains besoins vitaux sont critiques.

Les tests d'interaction, l'autonomie, les déplacements et les autres restrictions d'EA restent applicables.

Ces précautions visent à limiter les perturbations, mais ne garantissent pas que la danse ne puisse jamais interférer avec une autre activité.

## Possibilités de danse compatibles

Selon les contenus du jeu installés, les possibilités peuvent notamment inclure :

- Les chaînes hi-fi.
- Les pistes de danse.
- Les cabines de DJ.
- Les autres objets proposant des interactions de danse natives compatibles.

Le module ne crée pas de sources musicales et ne débloque pas les interactions indisponibles.

## Conservation des réglages

L'état d'activation et l'intensité du comportement danse sont enregistrés dans :

`better_control_settings.json`

Ces réglages sont conçus pour persister entre les sessions de jeu et les changements de zone.

Conservez ce fichier lors des mises à jour de Better Control si vous souhaitez préserver vos préférences.

Ces réglages sont externes aux parties sauvegardées et ne sont pas spécifiques à chaque porte, terrain ou foyer.

## Désactiver le comportement danse

Cliquez sur une porte, un portail ou une arche compatible, puis sélectionnez :

**Désactiver comportement danse**

Better Control retire le buff associé des Sims instanciés et arrête son service périodique de demandes de danse.

Les interactions de danse déjà en cours ou en attente peuvent ne pas s'arrêter immédiatement.

## Idées de gameplay

### Vie quotidienne du quartier

Choisissez Faible ou Normal pour introduire des danses spontanées occasionnelles sans encourager volontairement une activité constante.

### Fêtes et boîtes de nuit

Choisissez Fort pour favoriser une ambiance plus dynamique autour des objets de danse compatibles.

### Captures d'écran et narration

Expérimentez le niveau Extrême pour créer des scènes sociales animées. Revenez ensuite à une intensité inférieure si nécessaire.

## Dépannage

| Problème | Vérification ou solution |
| --- | --- |
| Les réglages de danse sont absents | Vérifiez le package facultatif, les fichiers principaux et l'activation des mods de script. Essayez une porte ou un portail compatible. |
| Un membre du foyer ne danse pas spontanément | Vérifiez que son statut Sim autonome est activé. |
| Un Sim temporairement contrôlé est exclu | Ce comportement est intentionnel. Libérez le Sim pour restaurer son admissibilité habituelle. |
| Les Sims ne dansent pas | Vérifiez les objets disponibles, les restrictions d'interaction, les activités en cours et les besoins. |
| Les Sims dansent trop fréquemment | Réduisez l'intensité ou désactivez le comportement. |
| Les Sims continuent à danser après la désactivation | Les interactions existantes peuvent devoir se terminer. La désactivation ne les annule pas nécessairement. |

## Désinstallation

1. Désactivez le comportement danse en jeu.
2. Sauvegardez votre partie et fermez complètement le jeu.
3. Retirez `BetterControl_Behaviour_Dance.package`.
4. Conservez les fichiers principaux si vous souhaitez continuer à utiliser les fonctionnalités de Better Control.

Consultez toujours les informations de compatibilité accompagnant votre version.

✢–✢–✢–✢–✢–✢–✢–✢–✢

*Plus de liberté. Plus d'immersion. Votre monde, à votre manière.*
