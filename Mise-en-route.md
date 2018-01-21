# Test du Teensy

# Test du GPS

# Test de la communication avec Stellarium

Un petit code est disponible pour tester la communication avec Stellarium dans le dossier Code/TestLX200Com.

Ce code simule une rotation sur l'axe de l'azimuth de 0 à 360°. Dans Stellarium, on doit voir le curseur bouger sur l'horizon. L'animation ci-dessous montre le résultat de ce code chargé sur le Teensy et de Stellarium configuré pour lire sur le port série virtuel (au travers du port USB du Teensy)

![Stel](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/teensyStellarium.gif)

Une fois le code chargé dans le Teensy, il est possible de tester à la main le code. Pour ce, il suffit d'envoyer au Teensy via le port série des requêtes de demande d'orientation.

Pour ce faire, il faut ouvrir le Moniteur série depuis Arduino Studio, et envoyer les commandes "#:GR#" et "#GD:" afin de recevoir l’ascension droite et la déclinaison. Le protocole de communication est décrit dans le document Datasheets\LX200CommandSet.pdf



# Test de l'horloge

# Test de la centrale inertielle