# Pushbullet

Utilisation du service de notification Pushbullet [[https://www.pushbullet.com]] .

Ce service gratuit permet d'envoyer des notifications sur différents équipements, à partir d'un programme en python par exemple.

Il faut créer un compte sur le site web, et demander une API key (My Account / Acces Tokens). Il est ensuite possible d'utiliser une librairie python permettant l'envoi de notifications par Pushbullet.

Pour installer la librairie sur le raspberry pi:
* `sudo apt install git -y`
* `cd ~/poulailler-console`
* `source venv/bin/activate`
* `pip install git+https://github.com/Azelphur/pyPushBullet.git`