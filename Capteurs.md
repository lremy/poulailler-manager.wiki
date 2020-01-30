# Température + humidité

Pour la démo utilisation du DHT11, code python disponible dans le kit de Marc.

Problème du DHT11: plage de températures = 0-50°, donc pas adapté à une utilisation extérieure.
* utilisation du Dallas 18B20 pour la température

Doc Dallas 18B20:
* [[https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf]]
* [[https://bigl.es/ds18b20-temperature-sensor-with-python-raspberry-pi/]]

Tutoriel suivi pour la lecture des sondes avec le Raspberry Pi:
* [[https://espace-raspberry-francais.fr/Composants/Sonde-de-temperature-DS18B20-sur-Raspberry-Francais/]]

Notes:
* les sondes de température doivent être connectées sur le port GPIO4 du Raspberry Pi impérativement
* les sondes doivent être montées en parallèle (pin de mesure)
* attention au sens de branchement: on trouve les deux versions pour le branchement du GND, broche droite ou broche gauche; il y a un détrompeur pour indiquer la broche GND (-) gravé sur le dessus de la sonde