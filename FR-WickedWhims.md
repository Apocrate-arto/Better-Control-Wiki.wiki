[🌐 Langues](Home) · [🇫🇷 Accueil](FR-Home) · [🇬🇧 English](EN-WickedWhims) · [🇪🇸 Español](ES-WickedWhims)

# Better Control — Intégration WickedWhims

> **Intégration facultative destinée aux joueurs adultes**
>
> Nécessite Better Control et une version compatible de WickedWhims.
>
> Cette intégration ne remplace pas WickedWhims.

Better Control facilite l'accès à certains réglages d'autonomie de WickedWhims directement depuis le mode Vie.

L'intégration utilise le système de configuration existant de WickedWhims plutôt que d'introduire ses propres animations ou un moteur d'autonomie indépendant.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Installation

Le fichier facultatif suivant est nécessaire :

`BetterControl_Behaviour_WickedWhims.package`

Installez-le aux côtés des fichiers principaux de Better Control.

WickedWhims doit être installé séparément.

✛ [Guide d'installation complet](FR-Installation)

## Compatibilité

Cette intégration est expérimentale et dépend de fonctions internes de WickedWhims.

Une implémentation antérieure a été développée et testée avec WickedWhims v185k. Il s'agit d'une référence historique de compatibilité, et non d'une garantie concernant les versions plus récentes.

Consultez toujours les notes de publication accompagnant votre version de Better Control.

## Accéder au menu de configuration

1. Passez en mode Vie.
2. Cliquez sur un canapé ou une causeuse compatible.
3. Recherchez les interactions de configuration WickedWhims proposées par Better Control.

Le canapé constitue uniquement un point d'accès aux réglages globaux.

L'utilisation de ces interactions de configuration ne nécessite pas que le Sim actif s'assoie sur le canapé.

Les actions disponibles dépendent des réglages actuels et des versions installées.

## Autonomie globale

Les interactions suivantes contrôlent l'interrupteur d'autonomie globale de WickedWhims.

| Interaction en jeu | Fonction |
| --- | --- |
| WickedWhims : Activer l’autonomie sexuelle globale | Active l'autonomie globale de WickedWhims. |
| WickedWhims : Désactiver l’autonomie sexuelle globale | Désactive l'autonomie globale de WickedWhims. |

Ces réglages affectent globalement WickedWhims, et pas uniquement le canapé, le Sim ou le terrain sélectionné.

Ils ne modifient pas le système général d'autonomie EA de Better Control.

## Réglages de fréquence globale

Better Control propose quatre configurations prédéfinies.

| Interaction en jeu | Configuration |
| --- | --- |
| WickedWhims : fréquence générale faible | Faible |
| WickedWhims : fréquence générale normale | Normal |
| WickedWhims : fréquence générale forte | Fort |
| WickedWhims : fréquence générale extrême | Extrême |

Chaque configuration modifie simultanément plusieurs paramètres natifs de WickedWhims.

Ces configurations sont propres à Better Control et ne doivent pas être confondues avec les configurations par défaut de WickedWhims.

En particulier, le niveau Normal ne restaure pas nécessairement les réglages d'origine de WickedWhims.

Il est possible de sélectionner une fréquence alors que l'autonomie globale est désactivée. Cette sélection n'active pas automatiquement l'interrupteur d'autonomie globale.

Le comportement obtenu dépend toujours des réglages de WickedWhims, de ses critères d'admissibilité et des conditions de gameplay disponibles.

## Autonomie réservée aux PNJ

Un mode supplémentaire permet à Better Control de filtrer les demandes autonomes de WickedWhims selon sa classification des PNJ.

| Interaction en jeu | Fonction |
| --- | --- |
| WickedWhims : Activer le mode PNJ uniquement | Active le filtre réservé aux PNJ. |
| WickedWhims : Désactiver le mode PNJ uniquement | Désactive le filtre réservé aux PNJ. |

Le filtre exige que les deux participants d'une demande autonome concernée soient considérés comme des PNJ par WickedWhims.

Les commandes du mode PNJ uniquement sont disponibles lorsque l'autonomie globale de WickedWhims est activée.

Cette classification ne doit pas être confondue avec le statut Sim autonome des membres du foyer proposé par Better Control.

Un Sim autonome du foyer ne devient pas nécessairement un PNJ pour WickedWhims.

✛ [Comprendre le contrôle et l'autonomie des Sims](FR-Core)

## Conservation des réglages

L'autonomie globale et les réglages de fréquence sont enregistrés par le gestionnaire de configuration natif de WickedWhims.

La préférence du mode PNJ uniquement est enregistrée séparément dans :

`better_control_settings.json`

Ce mode est désactivé par défaut lorsqu'aucun réglage antérieur n'existe.

Modifier directement les paramètres depuis WickedWhims peut rendre la configuration différente des configurations prédéfinies de Better Control.

## Limitations importantes

- Le menu des canapés modifie des réglages globaux et non ceux d'un meuble particulier.
- L'intégration ne fournit aucune animation.
- La compatibilité dépend de l'implémentation interne de WickedWhims.
- Désactiver le mode PNJ uniquement ne restaure pas les anciens réglages de fréquence.
- Retirer le package facultatif ne restaure pas automatiquement les paramètres précédemment enregistrés par WickedWhims.

Conservez une sauvegarde de votre configuration originale avant d'expérimenter d'autres réglages.

## Dépannage

| Problème | Vérification ou solution |
| --- | --- |
| Le menu de configuration est absent | Vérifiez les fichiers principaux de Better Control, le package facultatif, l'installation de WickedWhims et l'activation des mods de script. |
| Le menu est absent sur un canapé particulier | Essayez un autre canapé ou une autre causeuse compatible. |
| Certaines actions sont indisponibles | Vérifiez l'état actuel de l'autonomie globale et les réglages déjà appliqués. |
| Les commandes du mode PNJ uniquement sont absentes | Vérifiez que l'autonomie globale est activée et que les versions installées prennent en charge cette fonctionnalité. |
| Le comportement diffère des attentes | Examinez les paramètres natifs de WickedWhims et les critères d'admissibilité des Sims concernés. |
| Des problèmes apparaissent après une mise à jour de WickedWhims | Consultez les notes de publication et retirez temporairement l'intégration facultative si nécessaire. |

Pour signaler un problème, précisez la version du jeu, celle de Better Control, celle de WickedWhims et les informations de diagnostic pertinentes.

## Retirer l'intégration

1. Désactivez le mode PNJ uniquement s'il est actif.
2. Restaurez vos réglages préférés directement depuis WickedWhims.
3. Sauvegardez votre partie et fermez complètement le jeu.
4. Retirez `BetterControl_Behaviour_WickedWhims.package`.
5. Conservez les fichiers principaux de Better Control si vous souhaitez continuer à utiliser ses autres fonctionnalités.

Retirer cette intégration ne désinstalle pas WickedWhims.

✢–✢–✢–✢–✢–✢–✢–✢–✢

*Plus de liberté. Plus d'immersion. Votre monde, à votre manière.*
