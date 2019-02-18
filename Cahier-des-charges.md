## Ressources
- Python 3.7.0
- Django 2.1.7
- SQLite3 3.27.1
- Serveur de déploiement (à définir)
- Repository Github

## Introduction
Le principe est de permettre aux utilisateurs de créer une wishlist partagée pour que les personnes intéressées puisse trouver des idées ou s'organiser pour des cadeaux dans le cadre d'un anniversaire, mariage etc... Les utilisateurs peuvent s'enregistrer sur le site pour contribuer (partiellement ou entièrement) à un cadeau d'une wishlist.

## Rôles
### Utilisateurs non-connecté
* Ne peut pas créer de wishlist
* Peut accéder aux profil des autres utilisateurs
* Peut voir la wishlist des autres utilisateurs
* Ne peut pas voir les contributions
* Ne peut pas contribuer à un cadeau

### Utilisateur connecté
* Peut se créer une wishlist
* Peut éditer sa wishlist
* Ne peut pas voir les contributions sur sa propre wishlist
* Peut accéder aux profil des autres utilisateurs
* Peut voir la wishlist des autres utilisateurs
* Peut voir les contributions sur la wishlist des autres utilisateurs
* Peut contribuer à un cadeau

## Fonctionnalités minimales
Un utilisateur peut se créer un compte et ajouter des whishlists. Chacune d'entre elles est représentée par son nom (p.ex. "Liste de cadeaux - anniversaire"). Il peut y ajouter/retirer des cadeaux. Ces derniers sont constitués d'un nom, d'une description, d'un prix, d'une image et des liens (tout deux facultatifs). Ces informations sont entrées depuis un formulaire. L'utilisateur peut gérer les cadeaux ainsi que les wishlists depuis son "profil".

## Fonctionnalités visées
Un utilisateur peut rechercher une autre personne grâce à son pseudonyme. Il peut ainsi accéder au profil et aux wishlists de cet utilisateur. Il peut alors participer partiellement (ou entièrement) à l'un de ses cadeaux.
Le propriétaire de la wishlist ne peut pas voir l'avancement des contributions afin de conserver l'effet de surprise.
Un cadeau dont le prix est atteint est affiché différemment et un bouton permettant d'afficher les contributeurs remplace le bouton permettant de contribuer au cadeau.
Une contribution doit toujours être supérieure à 1.- et peut être modifiée par le contributeur.

## Fonctionnalités supplémentaires
Lors de l'ajout d'un cadeau à sa wishlist, un utilisateur peut entrer un lien vers le cadeau en question sur le site d'Amazon. Les informations du cadeau sont alors automatiquement lues et entrées dans le formulaire d'ajout. 
Enregistrer les cadeaux ajoutés par les utilisateurs dans une base données commune. Les utilisateurs peuvent ainsi directement sélectionner des cadeaux pré-enregistrés à leur wishlist.
Chat permettant la communication entre contributeurs d'un même cadeau.
Ajout d'utilisateurs à une liste de favoris pour accéder plus facilement à leur profils.
