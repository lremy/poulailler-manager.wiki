# Calcul avec python

Module PyEphem:
* [[https://rhodesmill.org/pyephem/]]
* complexe à utiliser
* trop complet
* python2

Calculer les lever et coucher de soleil en python3
* [[https://michelanders.blogspot.com/2010/12/calulating-sunrise-and-sunset-in-python.html]]
* adaptations à faire:
  * ligne 6: remplacer `from timezone import LocalTimezone` par `from dateutil.tz import *`
  * lignes 31/31/43: remplacer `datetime.now(tz=LocalTimezone())` par `datetime.now(tzlocal())`

# Trouver les latitude/longitude d'une coordonnée

* [[https://www.geoportail.gouv.fr/carte]]
* chercher par adresse
* les coordonnées se trouvent dans **Outils**(clé)/**Outils principaux**/**Afficher des coordonnées**
* utiliser le système **degrés décimaux**

# Test des éphémérides

Vérifier les éphémérides par rapport à une grande ville proche:
* [[https://www.ephemeride.com/calendrier/solaire/19/?act=CHGTYPE&type=1]]