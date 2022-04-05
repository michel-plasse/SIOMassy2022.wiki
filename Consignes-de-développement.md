# Consignes de développement

## Faire de très petits cycles, avec commit à la fin.
Il est essentiel de procéder pas à pas, avec une validation à chaque pas finalisé. C'est un peu diviser pour régner. Ainsi, nous pouvons revenir à toute étape où le code marchait. Psychologiquement, chaque pas nous rapproche du résultat final, c'est bien mieux que de se lancer dans un grand chantier où il faut parfois tout défaire pour refaire.

### Exemple de la fonctionnalité "lister les EFGs d'un canal"
Nous avons 4 éléments à créer en Java : le contrôleur, le modèle, la DAO et la JSP.
De plus, il faut tester à part le code SQL, pour être sûr en cas d'erreur que c'est la DA et non la requête qui a un souci.

1. Créer EFGsServlet, et dans son doGet, renvoyer
à la vue + créer EFGs.jsp qui affiche juste son nom (EFGs.jsp)
1. Créer EFG (modèle) + dans le doGet du contrôleur,
 instancier (en dur) EFG et le passer à la vue
request.setAttribute("efgs", efgs) + écrire la vue
1. Créer la DAO, avec sa méthode getAll, qui
renvoie les EFGs créés en dur à l étape 2 +
le controleur appelle la DAO avec le idCanal en dur 
1. Ecrire le code de la DAO, avec son throws 
SQLException + contrôler dans le contrôleur
la SQLException
1. Controleur récupère le idCanal et le passe à la
méthode de DAO
1. Controleur contrôle le paramètre idCanal

Nous avons ainsi 6 étapes. Autre avantage : les autres membres de l'équipe ont accès à notre dernière validation, ce qui accélère le travail de groupe. On parle d'_intégration continue_.

## Décisions de conception
