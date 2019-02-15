# Fonctionnalités minimales
### Page de connexion
* Entrer :
    * Email 
    * Mot de passe
* Redirection sur le profil

### Page d'inscription
* Création de compte :
    * Pseudonyme
    * Nom
    * Prénom
    * Email
    * Mot de passe et confirmation
* Redirection sur le profil

### Page de profil
* Affichage des wishlists de l'utilisateur
* Pour le propriétaire :
    * Cliquer sur le bouton d'ajout pour créer une nouvelle wishlist (affichage de la popup)
    * Cliquer sur le bouton de suppression pour supprimer une wishlist
* Pour tout le monde :
    * Cliquer sur une wishlist pour l'afficher

### Popup de création de wishlist
* Entrer :
    * Nom
    * Description
* Redirection sur la wishlist

### Page d'une wishlist
* Pour les cadeaux en cours :
    * Pour le propriétaire :
        * Cliquer sur le bouton d'ajout pour ajouter un nouveau cadeau
        * Cliquer sur le bouton de suppression d'un cadeau pour le supprimer
        * Cliquer sur le bouton de validation d'un cadeau pour le marquer comme "reçu"
    * Affichage du prix pour tout le monde
* Affichage adapté pour les cadeaux validés

### Page d'ajout de cadeau à une wishlist
* Entrer :
    * Nom
    * Prix
    * Image (facultatif)
    * Lien (facultatif)
* Redirection sur la wishlist

# Fonctionnalités visées
### Page d'accueil
* Recherche d'utilisateur par pseudonyme

### Page d'une whishlist
* Pour les cadeaux en cours :
    * Pour tout le monde (excepté le propiétaire) :
        * Affichage du % de contribution
        * Affichage d'un bouton permettant de contribuer au cadeau (popup demandant d'entrer le montant de la contribution)
* Si le montant est atteint l'affichage est adapté et un bouton permet de voir (dans un popup) la liste des contributeurs.

# Fonctionnalités supplémentaires
* Auto-complétion des informations d'un cadeau par l'API Amazon
* Chat permettant l'échange entre des contributeurs à un cadeau commun
* Base de données commune contenant des cadeaux pré-enregistrés pouvant être ajoutés aux wishlists
* Liste d'amis pour accéder plus rapidement aux wishlists de ses proches
