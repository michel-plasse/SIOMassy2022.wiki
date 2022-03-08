# Exemple de diagramme de séquence
Pour le produire, allez sur http://www.plantuml.com/plantum

<pre>
@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: POST /inscription\navec nom, prenom,\n email, mdp, dmp2
Controleur -> Controleur: verifier parametres
Controleur -> DAO: PersonneDao.insert(nom, ...)
DAO -> SGBD: INSERT INTO personne...
SGBD --> DAO: ok ou échec
DAO --> Controleur: ok ou SQLException
== si souci (email dupliqué par ex) ==
Controleur -> Vue: inscription.jsp
Vue -> Navigateur: formulaire avec erreurs

@enduml
</pre>
