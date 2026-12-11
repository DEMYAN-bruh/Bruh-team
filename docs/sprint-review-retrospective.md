# Sprint Review et rétrospective — TD5

## Sprint Goal

Avoir une application de gestion d'entraînement utilisable localement, avec un parcours cohérent : créer un programme, ajouter des exercices, puis enregistrer les séries et les charges.

## Sprint Review

### Fonctionnalités préparées

- **BT-1 — Créer un programme** : formulaire avec nom obligatoire, nombre de séances par semaine compris entre 1 et 7, validation des erreurs et message de confirmation.
- **BT-2 — Ajouter des exercices** : sélection d'un exercice, saisie des séries et répétitions avec contrôle des entiers positifs, puis affichage de l'exercice ajouté.
- **BT-5 — Enregistrer les séries et charges** : saisie de l'exercice, de la charge et des répétitions, validation des valeurs, puis affichage dans un récapitulatif.

### Traçabilité

Les trois fonctionnalités sont réalisées sur des branches dédiées et proposées par pull requests :

- BT-1 : `feature/BT-1-create-programme` — [PR #2](https://github.com/DEMYAN-bruh/Bruh-team/pull/2)
- BT-5 : `feature/BT-5-record-series` — [PR #3](https://github.com/DEMYAN-bruh/Bruh-team/pull/3)
- BT-2 : `feature/BT-2-add-exercises` — [PR #4](https://github.com/DEMYAN-bruh/Bruh-team/pull/4)
- Documentation : [PR #5](https://github.com/DEMYAN-bruh/Bruh-team/pull/5)

Les PR sont également ajoutées au [GitHub Project n°4](https://github.com/users/DEMYAN-bruh/projects/4), dans la colonne Review. Les liens Jira sont indiqués dans les PR et dans les commentaires Jira.

## Rétrospective

### Ce qui a bien fonctionné

- Les User Stories BT-1, BT-2 et BT-5 forment un parcours fonctionnel cohérent.
- Les critères d'acceptation couvrent les cas valides et les entrées invalides.
- Le travail est séparé par branche et chaque contribution est proposée par pull request.
- La dépendance BT-1 → BT-2 → BT-5 est documentée.

### Difficultés rencontrées

- Le dépôt et le tableau GitHub contenaient déjà des éléments d'un autre projet.
- Les invitations aux collaborateurs sont envoyées mais doivent encore être acceptées.
- Les reviews humaines et les éventuelles corrections ne peuvent être finalisées qu'après acceptation des invitations.

### Actions d'amélioration

- Faire accepter les invitations avant la prochaine séance.
- Faire relire chaque PR par un collaborateur et répondre aux commentaires.
- Ajouter des tests automatisés si l'application évolue au-delà des formulaires HTML.
- Fusionner uniquement les PR validées, puis déplacer les cartes vers Done et mettre à jour Jira.

## État de fin

Le périmètre fonctionnel, les branches, les PR, la documentation et la traçabilité sont préparés. La validation par les comptes collaborateurs reste l'étape dépendante d'une action humaine externe.
