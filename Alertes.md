# Pushbullet

Utilisation du service de notification Pushbullet [[https://www.pushbullet.com]] .

Ce service gratuit permet d'envoyer des notifications sur différents équipements, à partir d'un programme en python par exemple.

Il faut créer un compte sur le site web, et demander une API key (My Account / Acces Tokens). Il est ensuite possible d'utiliser une librairie python permettant l'envoi de notifications par Pushbullet.

La librairie est installée via le fichier [requirements.txt](https://github.com/lremy/poulailler-manager/blob/master/poulailler-console/requirements.txt).

La configuration de l'API key se fait dans le fichier [alerteur.conf](https://github.com/lremy/poulailler-manager/blob/master/poulailler-console/conf/alerteur.conf):
- ALERT_API_KEY : valeur de l'API key
- APP_NAME : nom de l'application (valeur au choix)

Source:
- https://pypi.org/project/pushbullet.py/0.9.1/