## Guide utilisateur
Pour démarrer le projet, il suffit de créer un environnement virtuel et exécuter la commande `pip install -r requirements.txt` pour installer les modules Python nécessaires.

Une fois cette étape effectuée, la commande `python manage.py runserver` permet de démarrer le serveur Python.

Pour démarrer les tests unitaires, il suffit d'exécuter la commande `python manage.py test`.

## Problèmes avec les fichiers static lors du déploiement
Nous avons du mettre un test afin de modifier le media_route en fonction de la version du site à utiliser (local ou sur le serveur) afin de supporter l'upload d'images et leur utilisation sur le site.