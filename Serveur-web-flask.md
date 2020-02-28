# Information

* [[https://flask.palletsprojects.com/en/1.1.x/installation/#install-create-env]]

# Procédure

1. copier le répertoire poulailler-console dans `/home/pi`
2. `sudo apt install python3-venv`
3. `cd /home/pi/poulailler-console`
4. `python3 -m venv venv`
5. `source ./venv/bin/activate`
6. `pip install -r requirements.txt`
7. `sudo chmod +x poulailler-deploy.sh`
8. `sudo ./poulailler-deploy.sh`

Le service web est accessible sur un navigateur web avec l'adresse IP ou le nom du Raspberry Pi sur le port 5000, par défaut: `http://raspberrypi.local:5000`.
Le service est lancé au démarrage du Raspberry Pi.