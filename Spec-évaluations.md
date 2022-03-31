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
En tant que formateur,<br/>
je peux lister mes évaluations (celles données ou que je vais donner),<br/>
pour avoir un tableau de bord et saisir les notes éventuellement.

### Critères d'acceptation
1. Toutes les évaluations que j'ai données et celles que j'ai planifiées sont affichées, et seulement elles.
1. Chacune affiche son intitulé, le nom de son canal, sa date, sa durée et si elle est corrigée.
1. Elles sont classées de la plus récente à la plus ancienne.
1. La liste est paginée, à raison de 10 par page.
1. Un bouton pour ajouter une évaluation est affiché.
1. Les évaluations futures (et elles seules) ont un bouton pour la supprimer.

## Planifier une évaluation (et la modifier ou la supprimer).
En tant que formateur,<br/>
Je peux planifier une évaluation,<br/>
Pour qu'elle soit visible par les étudiants.

### Critères d'acceptation
1. Je dois saisir l'intitulé, la date et la durée de l'évaluation.
1. Je dois choisir le canal dans une liste déroulante.
1. La date doit être postérieure à maintenant.
1. La durée s'écrit en nombre de minutes.
1. Je dois valider ma saisie.
1. Je suis redirigé vers la liste de mes évaluations.


