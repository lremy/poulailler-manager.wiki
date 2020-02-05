# Installation sans écran ni clavier

Sources:
* [[https://raspberry-pi.fr/raspberry-pi-sans-ecran-sans-clavier/]]
* [[https://desertbot.io/blog/headless-raspberry-pi-3-bplus-ssh-wifi-setup]]
* [[https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md]]
* [[https://community.gladysassistant.com/t/tutoriel-securiser-lacces-ssh-sur-votre-raspberry/2157]]
* [[https://espace-raspberry-francais.fr/Configuration/Changer-le-hostname-du-Raspberry-Pi/]]

# Réduire la consommation d'énergie

Sources:
* [[https://learn.pi-supply.com/make/how-to-save-power-on-your-raspberry-pi/]]
* [[https://www.jeffgeerling.com/blogs/jeff-geerling/raspberry-pi-zero-conserve-energy]]

# Procédure de configuration

* télécharger Raspbian Lite ([[https://raspberry-pi.fr/telechargements/]])
* installer Raspbian Lite sur carte SD ([[https://raspberry-pi.fr/creez-carte-sd-raspbian-raspberry-pi-windows/]] par exemple ou en flashant la carte SD avec Balena Etcher [[https://www.balena.io/etcher/]])
* copier les fichiers de conf (contenu du répertoire [RaspberryPi-configuration](https://github.com/lremy/poulailler-manager/tree/master/RaspberryPi-configuration)) sur la carte SD
* configurer la connexion wifi dans wpa_supplicant.conf
  * remplacer `MaBoxInternet `par le nom du réseau wifi auquel se connecter
  * remplacer `ClefSecurite `par le mot de passe de connexion au réseau wifi
* mettre en place de la carte SD dans le raspberry pi
* brancher l'alimentation de raspberry pi
* se connecter au raspberry pi par une connexion SSH
  * nom d'hôte : raspberrypi.local
  * login : pi
  * mot de passe : raspberry
* mettre à jour raspbian
  * `sudo apt update -y`
  * `sudo apt upgrade -y`
* changer le nom du raspberry pi
  * `sudo nano /etc/hosts` puis changer raspberrypi par le nouveau nom
  * `sudo nano /etc/hostname` puis changer raspberrypi par le même nom que ci-dessus
* redémarrer
  * `sudo reboot`
* reconnecter le ssh
  * nom d'hôte : nouveau-nom.local
  * login : pi
  * mot de passe : raspberry
* désactiver le hdmi (port utilisé pour l'écran)
  * `/usr/bin/tvservice -o`
* modifier la configuration du raspberry pi
  * `sudo raspi-config`
  * changer le mot de passe
  * modifier locale: ajouter fr_fr et mettre fr_fr par défaut
  * changer la timezone pour Europe + Paris
  * dans Interfaces, activer la caméra
* redémarrer
  * `sudo reboot`
* reconnecter le ssh
  * nom d'hôte : nouveau-nom.local
  * login : pi
  * mot de passe : nouveau mot de passe
* éditer le fichier /etc/modules avec `sudo nano /etc/modules` et y ajouter les lignes suivantes:
  * w1-gpio
  * w1-therm
  * snd-bcm2835
  * i2c-bcm2708
  * spi-bcm2708
  * i2c-dev
* éditer le fichier /etc/modprobe.d/raspi-blacklist.conf et y ajouter les lignes suivantes:
  * blacklist spi-bcm2708
  * blacklist i2c-bcm2708

Pour les plus avancés, améliorer la sécurité en configurant le ssh pour une connexion avec clés publique/privée.
