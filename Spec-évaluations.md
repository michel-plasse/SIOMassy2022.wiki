# Spécification évaluations
Une évaluation est un contrôle planifié par le formateur. Les étudiants voient le planning des évaluations, et le formateur peut ensuite saisir les notes. Il ne s'agit pas d'évaluations en ligne.

## Afficher les notes
En tant que formateur,
je peux lister les notes d’une évaluation,
pour renseigner l'administration ou avoir une vue globale de ses résultats

### Critères d'acceptation
1. Il faut être connecté en tant que formateur (normalement, sous-entendu par "en tant que").
1. La liste affiche pour chaque élément : le prénom et le nom de l'étudiant, et sa note.
1. La liste est triée par ordre alphabétique du nom.
1. Les étudiants affichés sont ceux du canal où l'évaluation a été donné.

## Saisir les notes
En tant que formateur,
je peux saisir les notes d'une évaluation,
pour que les étudiants en prennent connaissance, et que j'en ai une trace.

### Critères d'acceptation
1. La liste des étudiants du canal où est donné l'évaluation est affichée.
1. Chaque étudiant affiche son prénom, son nom, et un champ de saisie pour la note.
1. Chaque note doit être un nombre à au plus une décimale, entre 0 et 20 (compris).
1. Si l'étudiant était absent, je peux saisir ABS à la place de la note.
1. Toute note saisie est enregistrée sur le serveur : si je réactualise ma page, elle s'affiche.
1. Je peux confirmer la fin de ma saisie.
   1. Toutes les notes doivent être saisies
   1. Je suis redirigé vers la liste de mes évaluations.


## Lister les évaluations données ou que l'on va donner.
En tant que formateur,
Je dois lister les évaluations données ou que je vais donner,
Pour qu’elles soient visibles aux étudiants.

### Critères d'acceptation
1. Il faut être connecter en tant que formateur (l’appli refuse si ce n’est pas le cas). Je dois valider ma saisie.
1. Si je suis reconnu, je suis redirigé vers mon espace personnel.
1. Je peux directement gérer les évaluations dans une rubrique appropriée. Message de confirmation pour chaque action (« êtes-vous sur de vouloir… »).
1. J’ai ensuite la possibilité de faire afficher la liste des évaluations que j’ai rentré au préalable de même pour les autres utilisateurs (étudiant).

## Planifier une évaluation (et la modifier ou la supprimer).
En tant que formateur,
Je peux planifier une évaluation, la modifier et la supprimer dans le service du centre de formation,
Pour qu'elle soit visible par les étudiants.

### Critères d'acceptation
1. Il faut être connecter en tant que formateur (l’appli refuse si ce n’est pas le cas). Je dois valider ma saisie.
1. Si je suis reconnu, je suis redirigé vers mon espace personnel.
1. Je peux directement gérer les évaluations dans une rubrique appropriée. Message de confirmation pour chaque action (« êtes-vous sur de vouloir… »).



