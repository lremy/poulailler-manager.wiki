# Installation

Source:
* [[https://flask.palletsprojects.com/en/1.1.x/installation/#install-create-env]]

Procédure:
* copier le répertoire poulailler-console dans `/home/pi`
* `sudo apt install python3-venv`
* `cd /home/pi/poulailler-console`
* `python3 -m venv venv`
* `source ./venv/bin/activate`
* `pip install -r requirements.txt`
* `sudo chmod +x poulailler-deploy.sh`
* `sudo ./poulailler-deploy.sh`

Le service web est accessible sur un navigateur web avec l'adresse IP ou le nom du Raspberry Pi sur le port 5000, par défaut: `http://raspberrypi.local:5000`.
Le service est lancé au démarrage du Raspberry Pi.