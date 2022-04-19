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

## Modification de la base de données
Quand nous avons des changements à opérer sur le schéma de la base de données, il faut la recréer et la repeupler. Bien sûr, les changements de schéma induisent des changements dans la procédure stockée qui remet les données à jour : les INSERT doivent prendre en compte les nouvelles colonnes, celles renommées et celles supprimées, de même que les nouveaux tableaux.

Il faut ainsi :
1. Lancer dans workbench ou phpmyadmin create-siomassy2022.sql (ce script est en général celui généré par workbench à partir du diagramme de BD).
1. Lancer apply_to_all_tables.sql, utilisé dans la procédure de remise à jour.
1. Lancer éventuellement create-user.sql, pour renouveler les droits de l'utilisateur sur la base de données.
1. Lancer rest-siomass2022.sql pour réinitialiser les données.

## Nommage
1. Respecter les standard Java et SQL (camelCase en Java, minuscules avec souligné (underscore) en SQL)
1. Pour une url quelqueUrl, créer une servlet QuelqueUrlServlet


# Astuces de développement

# Insertion ou mise à jour de la base de données
Pour signaler la présence ou l'absence d'un étudiant, nous ajoutons une ligne dans presence_seance. Mais s'il faut changer
sa présence en absence ou l'inverse, nous voulons que l'insertion soit remplacée par une mise à jour.
C'est possible avec MySQL. Exemple simple avec le tableau canal :
<pre>
INSERT INTO canal(id_canal, nom)
VALUES(5, 'Valeur 5')
ON DUPLICATE KEY UPDATE nom='Valeur 5';
</pre>
Si le canal 5 n'existe pas, il est créé. S'il existe déjà, son nom est mis à 'Valeur 5'.