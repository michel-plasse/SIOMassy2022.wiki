# Spécifications inscription
## Récit utilisateur
_En tant que_ membre,<br/>
_je peux_ m'inscrire,<br/>
_pour_ accéder aux services du centre de formation.

## Critères d'acceptation
1. Je *dois* saisir mon nom, mon prénom, mon adresse mail, confirmation de mon adresse mail, mot de passe et confirmation de mon mot de passe.
1. Mon adresse email doit contenir un seul @ et un point après l'@.
1. Les adresses mails doivent être identiques.
1. Mon mot de passe doit comporter au moins une lettre, un chiffre, un symbole spécial (pas alphanumérique).
1. Mon mot de passe doit aussi composer au moins une majuscule et une minuscule. 
1. Les espaces en début ou en fin de l'identifiant et du mot de passe sont ignorés par l'application (elle fait comme s'ils n'étaient pas là).
1. Je dois valider ma saisie.
1. Si mon email est déjà utilisé par quelqu'un, l'inscription échoue et je suis averti.
1. Si ma saisie est correcte :
   1. Un message email m'est envoyé, avec un code pour confirmer mon inscription.
   1. Je suis redirigé vers le page de confirmation d'inscription.
   1. Je dois saisir le code je viens de recevoir par mail.
   1. Si le code n’est pas bon, j'en suis averti.
   1. Si le code est bon, je suis redirigé vers mon espace personnel.

