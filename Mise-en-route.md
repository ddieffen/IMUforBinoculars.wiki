# Test du Teensy

# Test du GPS

# Test de la communication avec Stellarium

Un petit code est disponible pour tester la communication avec Stellarium dans le dossier Code/TestLX200Com.

![Com](https://github.com/ddieffen/IMUforBinoculars/blob/master/Wiki/LX200.gif)

Ce code simule une rotation sur l'axe de l'azimuth de 0 à 360°. Dans Stellarium, on doit voir le curseur bouger sur l'horizon. L'animation ci-dessous montre le résultat de ce code chargé sur le Teensy et de Stellarium configuré pour lire sur le port série virtuel (au travers du port USB du Teensy)

![Stel](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/teensyStellarium.gif)

Avant de charger le code dans le Teensy, il est intéressant de mettre à jour la date, l'heure et la position de l'observateur. En effet le code se charge de réaliser la conversion Azimut/Élévation vers Ascension Droite/Déclinaison. 
Les coordonnées envoyées à Stellarium sont l’ascension droite et la déclinaison, alors pour que le changement de repère fonctionne bien, il faut que la data heure et lieu d'observation soient bien définis dans le code. Plus tard, nous utiliserons un GPS, l'EEPROM et une horloge RTC pour mettre à jour stocker ces informations.

```c_cpp
int uYYYY = 2018;
int uMM = 01;
int uDD = 21;
int uhh = 11;
int umm = 30;
int uss = 0;
int lonE = -4.0979; //longitude Est
int latN = 47.9975; //latitude Nord
```

Une fois le code chargé dans le Teensy, il est possible de tester à la main le code. Pour ce, il suffit d'envoyer au Teensy via le port série des requêtes de demande d'orientation.

![ComTest](https://github.com/ddieffen/IMUforBinoculars/blob/master/Wiki/LX200ComTest.png)

Pour ce faire, il faut ouvrir le Moniteur série depuis Arduino Studio, et envoyer les commandes "#:GR#" et "#GD:" afin de recevoir l’ascension droite et la déclinaison. Le protocole de communication est décrit dans le document Datasheets\LX200CommandSet.pdf

Il faut maintenant configurer Stellarium (n'oubliez pas de fermer le moniteur série, car le port série ne peut être ouvert par deux application simultanément). Pour configurer Stellarium, aller dans la fenêtre "Configuration générale", de là, cherchez le plugin "Pilotage télescope"

![conf generale](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/confStel01.png)

De là cliquez sur "Configurer" afin d'ajouter un nouveau télescope.

![ajouter](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/confStel02.png)

Dans la nouvelle fenêtre, configurer le télescope pour utiliser le bon port série (a vous de voir, chez moi il apparaît comme COM5 mais sur d'autres configurations il peut apparaître différemment). Configurez aussi le télescope pour utiliser le protocole LX200.

Le reste de le configuration est optionnelle, on peut lui donner un nom, afficher un réticule, tout cela dépend de vous.

![conf telscope](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/confStel03.png)
# Test de l'horloge

# Test de la centrale inertielle