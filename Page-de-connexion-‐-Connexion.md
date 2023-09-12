# Se connecter


## En tant qu’utilisateur enregistré, je souhaite accéder à mon espace personnel.
## Critères d’acceptation


Etant donné que je me trouve sur la page de connexion
Lorsque je renseigne correctement identifiant et mot de passe, et que je
clique sur “se connecter”
Alors je suis redirigé vers mon espace personnel (dashboard)

Etant donné que je me trouve sur la page de connexion
Lorsque je renseigne incorrectement identifiant ou mot de passe et que je
clique sur “se connecter”
Alors je reçois un message d’erreur m’indiquant qu’une erreur est présente
sur l’identifiant ou le mot de passe, et je ne suis pas redirigé vers le
dashboard

Etant donné que je me trouve sur la page de connexion
Lorsque je clique sur le bouton “mot de passe oublié” et je remplis le champs
avec une adresse mail enregistrée en base de données
Alors je vois un message m’indiquant qu’un mail m’a été envoyé à l’adresse
renseignée, et j’ai reçu sur cette adresse un mail contenant un lien vers le
formulaire de réinitialisation du mot de passe

Etant donné que je me trouve sur la page de connexion
Lorsque je clique sur le bouton “mot de passe oublié” et je remplis le champs
avec une adresse mail qui n’est pas enregistrée en base de données
Alors je vois un message m’indiquant que l’adresse mail n’est pas reconnue
et qu’il me faut donc créer un compte via le formulaire “Créer un compte”


Diagramme d'usage

![Connexion - Learn@home](https://github.com/daddyjanno/LearnAtHome/assets/100160246/30f63190-3bca-4dcb-8566-13c43283b669)