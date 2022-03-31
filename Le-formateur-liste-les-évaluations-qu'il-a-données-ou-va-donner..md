En tant que formateur,
Je dois lister les évaluations données ou que je vais donner afin qu’elles soient visibles aux étudiants.
**3 composantes à tout récit : rôle + fonctionnalité + bénéfice
Rôle : Formateur
Fonctionnalité : lister les évaluations 
Bénéfice : Tout les étudiants peuvent voir le listing complet de toutes les évaluations en cours, détaillés bien sûr.
**Critères d'acceptation :
1.	Il faut être connecter en tant que formateur (l’appli refuse si ce n’est pas le cas). Je dois valider ma saisie.
2.	Si je suis reconnu, je suis redirigé vers mon espace personnel.
3.Je peux directement gérer les évaluations dans une rubrique appropriée. Message de confirmation pour chaque action (« êtes-vous sur de vouloir… »).
4.J’ai ensuite la possibilité de faire afficher la liste des évaluations que j’ai rentré au préalable de même pour les autres utilisateurs (étudiant).

**Diagramme d’activité :
@startuml
participant Navigateur
participant Vue
Navigateur -> Controleur: GET /lister les evaluation\navec nom, date, type...
Controleur -> Controleur: récuperer parametres
Controleur -> DAO: EvaluationDao.select(date, type...)
DAO -> SGBD: SELECT *evaluation...
SGBD --> DAO: ok ou échec
DAO --> Controleur: ok ou SQLException
== si soucis (pas d'évaluations par exemple) ==
Controleur -> Vue: listeEvaluation.jsp
Vue -> Navigateur: message erreur
@enduml


