# ****Afficher un EFG

En tant que membre, je veux afficher un EFG, pour effectuer un entrainement via un questionnaire ou un QCM

## ****Critère d’acceptation

 En tant que participant, je peux afficher un exercice en groupe, pour savoir qui travaille avec qui et voir qui est encore disponible

## ****Tests d'acceptation

Sont affichés le id, le nom et les consignes de l'exercice, et le prénom/nom du formateur l'ayant donné.

    Les groupes sont listés.
    Chaque groupe affiche la liste des membres.
    Chaque membre affiche son prénom et son nom.
    Les membres qui ne sont pas encore dans un groupe sont listés à part.
    Chaque groupe a au minimum 2 personnes.
    Aucun groupe n'a plus de membres que le nombre de membres existants / nombre de groupe + 1.
    Quand tous les membres sont dans un groupe, le nombre de groupes est celui défini lors de la création de l'exercice.
    Tant qu'il y a moins de groupes que celui prévu, un membre peut créer un groupe.
    Tant que je ne suis dans aucun groupe, je peux m'ajouter à un groupe qui n'est pas complet.
    Tout membre ne peut être que dans un groupe au plus.

## ****Conception

Dans le tableau efg, nous stockons les effectifs voulus des groupes (colonne 'groupes') sous la forme d'une chaine de caractères (ex : '4,4,3,3'). Il est important que les valeurs soient en ordre décroissant. Le contrôleur qui assure la création de l'EFG doit le garantir.

Ensuite, quand l'utilisateur crée un groupe ou ajoute un membre à un groupe, nous pouvons écrire un déclencheur dans la base de données. En fait, 2 déclencheurs, un sur insert de groupe_efg, et un sur insert de membre_groupe_efg.

Ces 2 déclencheurs vont vérifier que :

    Il n'y a pas plus de groupes prévus.
    Chaque groupe n'a pas plus de membres que le nombre prévu.

> La 1ere condition se vérifie en fabriquant un tableau JSON : en supposant que la liste des effectifs des groupes soit dans la variable list, il faut que JSON_LENGTH(CONCAT('[', list, ']')) < JSON_LENGTH(CONCAT('[', groupes, ']')).

> La 2de condition se vérifie via groupes_fabriques < groupes, où groupes_fabriques est obtenu ainsi :

SELECT GROUP_CONCAT(nb) AS nbs
FROM (
    SELECT id_createur, count(*) AS nb
    FROM membre_groupe_efg
    WHERE id_efg = NEW.id_efg
    GROUP BY id_createur
    ORDER BY nb DESC
) t;

Lors de la création de l'EFG, cette chaîne de caractères vaut NULL. Quand un utilisateur crée un groupe puis qu'un membre y est ajouté, la chaîne vaut '1'. Ensuite cette chaîne évolue et prend la forme 'n1,n2...,nk', avec n1 <= n2 <= ... nk. Si la répartition est correcte, tant que les groupes ne sont pas au complet, chaque groupe formé a au plus le nombre de membres du groupe prévu correspondant.

C'est pourquoi il faut que dans la colonne groupes, les valeurs soient triées par ordre décroissant. De même, pour avoir la même forme que le résultat de GROUP_CONCAT, il faut qu'il n'y ait pas d'espace après le séparateur (la virgule). Tout ça a sans doute l'air compliqué, mais c'est qu'en fait il s'agit d'une fonctionnalité sophistiquée malgré une apparente simplicité d'usage. Donc, c'est intéressant, pas vrai ?

