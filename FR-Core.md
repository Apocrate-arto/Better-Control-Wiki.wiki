[🌐 Langues](Home) · [🇫🇷 Accueil](FR-Home) · [🇬🇧 English](EN-Core) · [🇪🇸 Español](ES-Core)

# Better Control — Fonctionnalités principales

*Contrôlez qui vous voulez, quand vous le voulez, sans perdre l'esprit des Sims 4.*

Better Control offre davantage de liberté dans la sélection et l'autonomie des Sims, sans modifier définitivement leur appartenance au foyer.

Les fonctionnalités présentées ici font partie du mod principal et ne nécessitent aucun module comportemental facultatif.

✛ [Guide d'installation](FR-Installation)

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Comprendre le contrôle des Sims

Better Control distingue trois notions :

- L'appartenance au foyer.
- Le contrôle par le joueur.
- Le comportement autonome.

Ces notions sont liées, mais ne doivent pas nécessairement partager le même état.

| Statut du Sim | Membre du foyer actif | Contrôlable | Autonomie générale |
| --- | --- | --- | --- |
| Sim ordinaire du foyer | Oui | Oui | Réglages EA |
| Sim extérieur ordinaire | Non | Non | Systèmes EA |
| Sim temporairement contrôlé | Non | Oui | Désactivée |
| Sim autonome du foyer | Oui | Oui | Complète |

## Contrôler temporairement les Sims extérieurs au foyer

Better Control permet de prendre temporairement le contrôle des Sims admissibles qui n'appartiennent pas à votre foyer actif.

### Prendre le contrôle

1. Passez en mode Vie.
2. Cliquez sur un Sim admissible extérieur au foyer.
3. Ouvrez le menu **Actions**.
4. Sélectionnez **Rendre jouable**.

Le Sim est ajouté à la barre de sélection sans rejoindre définitivement votre foyer.

Better Control tente de sélectionner automatiquement le Sim nouvellement contrôlé.

Vous pouvez également alterner entre vos Sims du foyer et les Sims temporairement contrôlés depuis la barre de sélection.

### Qu'est-ce qui change ?

Pendant le contrôle temporaire :

- Le Sim devient sélectionnable.
- Son autonomie générale est désactivée.
- Better Control tente d'empêcher certains départs automatiques.
- Les informations relatives aux besoins, aux relations et à l'inventaire sont actualisées lors de sa sélection.
- Les comportements facultatifs Better Control applicables sont suspendus pour ce Sim.

Le Sim reste membre de son foyer d'origine.

### Visites résidentielles

Better Control utilise les permissions de visite résidentielle natives d'EA pour faciliter l'accès des Sims temporairement contrôlés à la résidence du foyer actif.

Cela ne donne pas un accès illimité à toutes les portes verrouillées, pièces privées ou zones restreintes.

Les contraintes de déplacement et les autres restrictions d'accès d'EA peuvent toujours s'appliquer.

### Libérer un Sim

Cliquez sur le Sim temporairement contrôlé et sélectionnez :

**Actions → Retirer du contrôle**

Le Sim est retiré de la barre de sélection et retrouve son statut de jeu habituel.

Better Control retire la permission résidentielle associée au contrôle temporaire et réapplique les comportements facultatifs auxquels le Sim est admissible.

Si nécessaire, le mod tente de transférer le contrôle vers un autre Sim valide.

## Sims autonomes du foyer

Vous souhaitez vous concentrer sur un seul Sim pendant que les autres membres du foyer vivent leur propre vie ?

Better Control permet d'attribuer une autonomie complète à certains membres du foyer, sans les retirer de celui-ci ni empêcher définitivement leur contrôle par le joueur.

### Activer le statut autonome

1. Cliquez sur un membre admissible de votre foyer actif.
2. Ouvrez le menu **Actions**.
3. Sélectionnez **Activer statut Sim autonome**.

Le Sim reste membre du foyer et demeure sélectionnable et contrôlable.

Better Control active son autonomie complète ainsi que la randomisation de ses comportements autonomes.

Le mod peut changer le Sim actif lors de l'activation de ce statut.

### Jouer avec un Sim autonome du foyer

Vous pouvez sélectionner un Sim autonome du foyer depuis la barre de sélection et lui donner des instructions.

Sélectionner ce Sim ne désactive pas automatiquement son statut autonome.

Vous pouvez ainsi alterner entre le contrôle direct et un comportement plus indépendant, sans modifier son appartenance au foyer.

### Restaurer l'autonomie ordinaire

Cliquez sur le Sim autonome du foyer et sélectionnez :

**Actions → Retirer statut Sim autonome**

Le Sim retrouve les réglages ordinaires d'autonomie d'EA.

## Panneau des relations

Le mod principal intègre également ses interactions dans le panneau des relations.

Selon la cible et le contexte du jeu, vous pouvez accéder aux interactions Better Control depuis l'entrée d'un Sim dans ce panneau.

Leur disponibilité reste soumise aux conditions d'admissibilité de chaque interaction.

## Persistance et déplacements

Les deux statuts Better Control obéissent à des règles de persistance différentes.

### Contrôle temporaire

Le contrôle temporaire ne constitue pas un changement permanent d'appartenance au foyer ou à la sauvegarde.

Il est géré pendant la session ou la zone active et peut être réinitialisé lors d'un voyage ou d'un changement de zone.

Il peut être nécessaire de rendre de nouveau le Sim jouable après un déplacement ou un rechargement.

### Statut autonome du foyer

Le statut autonome des Sims du foyer est conçu pour persister entre les sessions de jeu et les changements de zone.

L'implémentation décrite ici enregistre ces informations dans :

`better_control_pnj_foyer.json`

Conservez ce fichier lors des mises à jour de Better Control si vous souhaitez préserver les statuts autonomes enregistrés.

Il est distinct des fichiers de sauvegarde du jeu. Pensez à le sauvegarder avec vos parties lorsque vous transférez ou restaurez vos données de jeu.

## Exemples de gameplay

### Un ami en visite

Prenez temporairement le contrôle d'un ami venu rendre visite à votre foyer afin d'organiser une sortie ou de diriger ses activités sans l'ajouter définitivement au foyer.

Libérez-le lorsque vous avez terminé.

### Un foyer indépendant

Activez le statut autonome de certains membres du foyer pendant que vous vous concentrez sur le Sim dont vous souhaitez suivre l'histoire.

Vous pouvez toujours sélectionner ces Sims autonomes lorsque vous souhaitez intervenir.

### Narration et mise en scène

Alternez entre le contrôle temporaire des Sims extérieurs et l'autonomie des membres du foyer pour créer des scènes et des histoires plus flexibles.

## Compatibilité et limitations

Better Control cherche à préserver les mécaniques natives d'EA/Maxis.

Le contrôle temporaire ne rend pas un Sim extérieur identique à un membre ordinaire du foyer dans tous les systèmes du jeu.

Certaines interactions, possibilités de déplacement, situations ou fonctionnalités d'interface peuvent rester soumises aux restrictions d'EA.

L'implémentation comporte des adaptations ciblées pour certaines interactions de cuisine et de consommation des repas. Cela ne garantit pas le fonctionnement de toutes les recettes, activités de fabrication ou interactions spéciales.

Les mods qui modifient la sélection des Sims, la gestion des foyers, l'autonomie ou les permissions de visite peuvent nécessiter des vérifications de compatibilité supplémentaires.

## Revenir au fonctionnement normal

Avant de désinstaller Better Control :

1. Libérez les Sims extérieurs temporairement contrôlés.
2. Retirez le statut Sim autonome des membres du foyer concernés.
3. Restaurez les réglages normaux des modules facultatifs installés.
4. Sauvegardez votre partie et fermez complètement le jeu.

Conservez une copie de vos sauvegardes et suivez le guide d'installation pour retirer le mod.

✢–✢–✢–✢–✢–✢–✢–✢–✢

*Plus de liberté. Plus d'immersion. Votre monde, à votre manière.*
