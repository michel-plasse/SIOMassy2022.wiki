# Specs Sondages
Un sondage est une question rapide posée par le formateur pour avoir du retour : question libre, pouces (comme sur discord et framateam), choix parmi quelques options.

## Lister les sondages d'un canal
En tant que participant, je peux afficher la liste des sondages, pour voir les réponses postées sur chacun.

### Tests d'acceptation
1. Sont affichés l'énoncé, l'auteur du sondage
1. L'auteur est affiché par ses prénom et nom.
1. Si la question est de type pouce (oui/non) ou QCM, chaque option et le nombre d'étudiants l'ayant choisie sont affichés
1. Si la question est de type texte libre, les réponses avec le nombre d'étudiants l'ayant choisie sont affichées. 
1. Un clic sur un sondage affiche le détail du sondage.

## Affichage d'un sondage
En tant que participant,
je peux voir les résultats d'un sondage,
pour en faire la synthèse ou l'analyse

### Tests d'acceptation
1. Sont affichés l'énoncé et l'auteur du sondage (prénom et nom).
1. La réponse (ou non réponse) de tous les membres du canal associé au sondage sont affichées.
1. Les lignes sont triées par ordre alphabétique du nom du membre.
1. Chaque réponse comprend les prénoms et nom du membre, avec sa réponse s'il en a donné une.

## Créer un sondage
En tant que formateur,
je peux créer un sondage dans un canal,
pour avoir un retour rapide des participants

### Tests d'acceptation:

1. Je dois choisir un type de sondage. 
  (pouce,oui/non,choix-multiples,saisie-libre)
1. Je dois saisir la question du sondage
1. Si choix multiples
   1. je dois ajouter au moins deux choix 
   1. je dois ajouter dynamiquement au formulaire à l'aide d'un bouton "Ajouter"
   1. Je dois spécifier si ce nouvel ajout est une réponse juste/incorrecte ou indéfinie.
1. Je dois valider le sondage
1. Le sondage apparait dans la liste des sondages du canal

## Répondre à un sondage
En tant que participant,
je peux répondre à un sondage,
pour donner du retour à l'auteur du sondage

### Tests d'acceptation
1. Si c'est une question de type pouce (oui/non) ou à options, les options sont affichées et je peux en sélectionner une et une seule.
1. Si c'est une question libre, je peux saisir ma réponse dans un champ de saisie.
1. Si c'est une question libre, je dois valider ma réponse.
1. Dans les 3 cas, ma réponse est prise en compte dans la liste des sondages.
&. Si j'ai déjà répondu au sondage, ma nouvelle réponse remplace l'ancienne.