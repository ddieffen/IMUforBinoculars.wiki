# Test du Teensy

Tout d'abord installer l'interface de programmation (IDE) "Arduino IDE", ensuite installer l'extension spécifique pour Teensy appelée "teensyduino".

Une fois que ces deux programmes ont été installés, vous pouvez tenter de démarrer Arduino et de charger le programme d'exemple "Blink" qui fait clignoter la diode intégrée à la carte.

![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/ArduinoBlink.png)

Une fois que le programme est chargé dans Arduino IDE, il faut s'assurer que le Teensy est bien branché sur le port USB et  qu'il soit bien détecte par le PC comme port série virtuel. Ensuite, il faut configurer Arduino IDE pour lui indiquer les options de programmation. Pour ce faire, regardez la capture d'écran ci-dessous:

![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/TeensyArduinoConfig.png)

Une fois que tout est bien configuré vous pouvez cliquer sur "Téléverser", une autre petite fenetre va apparaitre, il s'agit du module pour programmer le Teensy:

![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/ArduinoUpload.png)

Une fois ces deux programmes installés, charger l'exemple de la LED clignotante sur le Teensy et voir si cela se passe bien et que la LED clignote bien.

![](https://github.com/ddieffen/IMUforBinoculars/blob/master/Wiki/TeensyBlink.gif)

# Test du GPS

Afin de test la communication avec le GPS il faut tout d'abord relier les pin du GPS à la platine Teensy. Le Tx du GPS va se connecter au Rx du Teensy et inversement. Le VCC du GPS se connecte sur la broche Vin du Teensy. De cette manière le GPS est alimenté par le port USB. Le pin PPS du GPS est inutilisé pour le moment, mais peut être connecté sur un des GPIO de la platine au cas ou nous aurions besoin d'un signal à 1Hz stable.

![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Schematics/GPSOnly_bb.png)

Une fois les connections faites, charger le code de test qui est situé dans le dossier Code/testGPSTeensyCom. Lorsque le code est chargé ouvrez le moniteur série. Vous devriez voir des phrases au standard NMEA0183 envoyées par le GPS. Si vous ne les voyez pas tentez différentes vitesses de communication : 4800bps et 9600bps

Une fois que les phrases NMEA0183 arrivent, attendez que le GPS obtiennes une position fixée en latitude et longitude. Cela peut prendre beaucoup de temps si le GPS n'a pas été démarré depuis longtemps ou si il à été déplacé sur de grandes distances.

![NMEA0183](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/NMEA0183.gif)

Vous devriez voir les lignes de test suivantes dans le moniteur série. Je vous laisse regarder la norme NMEA0183 pour les comprendre, pour notre application, la librairie TinyGps se charge de les décoder, et de nous donner accès à des valeurs latitudes longitudes "propres"

```c_cpp
$GPTXT,01,01,02,u-blox ag - www.u-blox.com*50
$GPTXT,01,01,02,HW  UBX-G70xx   00070000 *77
$GPTXT,01,01,02,ROM CORE 1.00 (59842) Jun 27 2012 17:43:52*59
$GPTXT,01,01,02,PROTVER 14.00*1E
$GPTXT,01,01,02,ANTSUPERV=AC SD PDoS SR*20
$GPTXT,01,01,02,ANTSTATUS=DONTKNOW*33
$GPTXT,01,01,02,LLC FFFFFFFF-FFFFFFED-FFFFFFFF-FFFFFFFF-FFFFFFFD*2D
$GPRMC,115409.92,V,,,,,,,210118,,,N*75
$GPVTG,,,,,,,,,N*30
$GPGGA,115409.92,,,,,0,00,99.99,,,,,,*65
$GPGSA,A,1,,,,,,,,,,,,,99.99,99.99,99.99*30
$GPGSV,2,1,06,02,28,221,,05,68,288,,07,54,064,,09,22,081,*78
$GPGSV,2,2,06,20,13,309,,21,00,338,*7E
$GPGLL,,,,,115409.92,V,N*49
$GPTXT,01,01,02,ANTSTATUS=INIT*25
$GPRMC,115411.00,V,,,,,,,210118,,,N*77
$GPVTG,,,,,,,,,N*30
$GPGGA,115411.00,,,,,0,00,99.99,,,,,,*67
$GPGSA,A,1,,,,,,,,,,,,,99.99,99.99,99.99*30
$GPGSV,2,1,06,02,28,221,30,05,68,288,34,07,54,064,38,09,22,081,*77
$GPGSV,2,2,06,20,13,309,28,21,00,338,*74
$GPGLL,,,,,115411.00,V,N*4B
$GPRMC,115411.50,V,,,,,,,210118,,,N*72
$GPVTG,,,,,,,,,N*30
$GPGGA,115411.50,,,,,0,03,2.97,,,,,,*5D
$GPGSA,A,1,05,07,02,,,,,,,,,,3.13,2.97,1.00*0C
$GPGSV,2,1,06,02,28,221,29,05,68,288,35,07,54,064,37,09,22,081,*71
$GPGSV,2,2,06,20,13,309,28,21,00,338,*74
$GPGLL,,,,,115411.50,V,N*4E
$GPTXT,01,01,02,ANTSTATUS=OK*3B
$GPRMC,115412.00,A,4759.64342,N,00405.89396,W,0.277,,210118,,,A*6D

LAT=
47994056.000000
 LON=
-4098233.000000
 SAT=
0
 PREC=
0

$GPVTG,,T,,M,0.277,N,0.513,K,A*26
$GPGGA,115412.00,4759.64342,N,00405.89396,W,1,04,1.78,52.7,M,50.3,M,,*74
LAT=
47994056.000000
 LON=
-4098233.000000
 SAT=
4
 PREC=
178
```

Une fois que le GPS est fixé, le code nous affiche une latitude et longitude propre. Il est aussi possible de récupérer l'heure et une information nous donnant accès au temps écoulé depuis la dernière mise a jour de la position dans le GPS.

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

La platine Teensy intègre une horloge RTC, ceci permet de stocker l'heure et surtout, de la faire avancer même lorsque le Teensy n'est pas alimenté. Pour que cela fonctionne il faut ajouter un quartz à 32.768 kHz sur l'arrière de la platine et une pile de 3V. La pile va se contenter d'alimenter l'horloge RTC lorsque le Teensy n'est pas alimenté par le port USB et le quartz est fait garder l'horloge à l'heure. (2^15 = 32768, ou en version binaire 0b1000000000000000, le prescaler du RTC compte de 0 à 32768 pour donner un intervalle de sortie à 1Hz)

Afin de faire fonctionner l'horloge RTC, il faut ajouter a la platine une pile 3V et un quartz. La pile se soude bien, pour le quartz il faut un bon fer bien pointu et de la patience:

![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Schematics/BatteryOnly_bb.png)
![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/Quartz.jpg)

# Test du stockage en mémoire EEPROM

Tout d'abord attention, il faut utiliser le stockage EEPROM avec parcimonie. En effet la mémoire est fait pour pouvoir stocker environ 100 000 fois une valeur. Après ça, l'emplacement risque d’être corrompu et de ne plus bien stocker les valeurs. Il faut donc uniquement utiliser le stockage à la mise sous tension et a l’arrêt du microcontrôleur, mais pas dans une boucle for à 1 kHz.

# Test de la centrale inertielle

La centrale inertielle se connecte a la platine Teensy au moyen de 4 fils : deux pour l'alimentation, et deux autres pour le bus I2C.

![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Schematics/IMUOnly_bb.png)

Si vous avez des problèmes de communication, ou pour l'explication sur les deux résistances, allez voir la page dépannage.

Afin de tester la centrale inertielle, charger le code du dossier Code/testIMUCom/ dans le Teensy. Démarrer rapidement un moniteur série afin de voir les messages du microcontrôleur.

Après le démarrage vous devriez voir sur le port série quelques messages relatif à l'initialisation du microcontrolleur et de la centrale inertielle

```c_cpp
Ports et LED initialisés
MPU9250
9-DOF 16-bit
motion sensor
60 ug LSB
MPU9250 I AM 71 I should be 71
```

Ceci nous montre que le Teensy est bien initialisé et que la centrale inertielle répond correctement à son adresse sur le bus I2C.

l faut maintenant que le capteur soit bien à plat et ne bouge surtout pas. Une procédure de calibration va exciter le capteur de manière microscopique afin d'en mesurer la réponse. Cette réponse va être comparée à la calibration réalisée en usine et un ratio en % va indiquer la différence entre la calibration usine et celle qui viens de se produire.

```c_cpp
MPU9250 is online, starting self test and calibration...
Be flat and motionless
Be flat and motionless
Be flat and motionless
Be flat and motionless
Be flat and motionless
x-axis self test: acceleration trim within : -0.3% of factory value
y-axis self test: acceleration trim within : 1.0% of factory value
z-axis self test: acceleration trim within : 3.4% of factory value
x-axis self test: gyration trim within : 0.6% of factory value
y-axis self test: gyration trim within : 0.5% of factory value
z-axis self test: gyration trim within : 0.4% of factory value
MPU9250 bias
 x   y   z  
-7123-345mg-1.91.80.2o/s
```

Maintenant le programme va tenter d’appeler le magnétomètre qui est à une adresses différente sur le même bus I2C

```c_cpp
AK8963 I AM 48 I should be 48
AK8963 initialized for active data mode....
```

Ceci nous montre qu'il y a une bonne communication entre le Teensy et le magnétomère. Une fois que la communication est établie, 256 points de mesures sur les axes X, Y et Z du magnétomètre vont être réalisés. Ces mesures servent à calibrer les amplitudes et offset des mesures sur le magnétomètre.

```c_cpp
Mag Calibration: Wave device in a figure eight until done!
Magnetic Calib. 0/256
Magnetic Calib. 1/256
Magnetic Calib. 2/256
Magnetic Calib. 3/256
...
...
Magnetic Calib. 255/256
Mag Calibration done!
X-Axis sensitivity adjustment value 1.19
Y-Axis sensitivity adjustment value 1.19
Z-Axis sensitivity adjustment value 1.14
AK8963
ASAX 
1.19
ASAY 
1.19
ASAZ 
1.14
```

Une fois cette calibration réalisée, l'algorithme de Sebastian Madgwick permettant le calcul des angles Yaw, Pitch et Roll est appelé des que de nouvelles données sont reçues de la centrale inertielle au travers du bus I2C. Cet algorithme va intégrer les accélérations en rotation et corriger les mesures en utilisant le vecteur gravité et le nord magnétique. Le programme donne ainsi une estimation des 3 angles Yaw, Pitch et Roll


```c_cpp
Yaw, Pitch, Roll: 323.46, 67.63, -59.96
Yaw, Pitch, Roll: 323.53, 67.63, -59.89
Yaw, Pitch, Roll: 323.57, 67.62, -59.85
Yaw, Pitch, Roll: 323.61, 67.62, -59.81
Yaw, Pitch, Roll: 323.65, 67.61, -59.77
```