@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: POST /question
Controleur -> Controleur: récupère id_question \nde la question 
Controleur -> DAO:QuestionDao\
DAO -> SGBD: SELECT... 
SGBD --> DAO: lignes ou échec
DAO --> Controleur:List<Question> ou SQLException
Controleur -> Vue: Question.jsp
Vue -> Navigateur: affiche la reponse

@enduml