# Gestion des canaux

## Lister les canaux
En tant que membre,
je peux lister mes canaux,
pour pouvoir y participer

## Critère d’acceptation
1. Tous les canaux dont je suis membre sont affichés.
1. Chaque canal affiche son nom.
1. Une bulle d'aide m'indique les prénom et nom de son créateur.
1. Ils sont triés par ordre alphabétique.
1. Si je suis administrateur
   1. Un bouton pour ajouter un canal est affiché.
   1. Un bouton pour supprimer le canal est affiché à côté de son nom.


## Gérer les canaux
En tant qu'administrateur,
je peux ajouter un canal,
pour fournir un espace dédié à un besoin particulier (session, module, sujet ...).

## Critère d’acceptation
1. Je dois saisir le nom du canal
1. Je dois valider ma saisie.
1. Je suis redirigé vers la liste de mes canaux.
1. Le nouveau canal est présent dans la liste.
1. Je suis indiqué être le créateur du canal.

## Gérer les membres d'un canal
En tant que formateur ou gestionnaire, 
je peux _ajouter _un étudiant dans un canal,
pour qu'il puisse accéder aux éléments de ce canal (sondage, EFG, évaluations ...)

## Critère d’acceptation
1. Je dois saisir l'email de l'étudiant et valider.
1. Si l'étudiant est déjà dans le canal, j'ai un message d'erreur.
1. Sinon, je suis redirigé vers la liste des membres du canal.
1. Cette liste contient l'étudiant de email saisi.

## Lister les membres d'un canal
En tant que membre,
je peux lister les membres d'un canal,
pour savoir qui y participe.

## Critère d’acceptation
1. La liste affiche les membres par ordre alphabétique du nom.
1. Chaque membre affiche le prénom, le nom et le email.
1. Un bouton pour supprimer le membre du canal est affiché, seulement si je suis formateur ou administrateur.


