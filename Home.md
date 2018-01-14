Welcome to the IMUforBinoculars wiki!

# Principe général

L'idée générale est d'aider à pointer une paire de jumelles vers le ciel afin d'identifier assez rapidement les étoiles et autres objets que l'on observe dans le ciel.
Cette idée fut initiée en 2008 lors d'un projet fait à l'école avec deux de mes collègues. A cet époque nous l'avions appelé le StarPointer car nous attachions les gyromètres au bout de la main de l'utilisateur.

Pour ce projet, un capteur MPU-9250 est utilisé, il permet de mesurer les accélérations linéaires, les accélérations en rotation, et le champ magnétique environnant. Une fois calibrés ces capteurs transmettent leurs mesures sur un bus I2C. Ces mesures sont ensuite interprétées par un algorithme de fusion de données qui à pour rôle d'intégrer les accélérations en rotation, et de corriger l'angle estimé en utilisant le vecteur gravité et le vecteur nord magnétique.

Le GPS n'est utilisé qu'a la mise en route du système afin de mettre à jour la position et l'heure du microcontrôleur. Cette position et heures sont stockés. Une horloge RTC se charge de maintenir le système à l'heure, même hors tension, et la position est stockée en mémoire EEPROM.

Afin de transmettre des coordonnées de la direction pointée au logiciel Stellarium, il faut calculer l'heure sidérale locale et par un changement de repère on peut en déduire l’ascension droite et la déclinaison. Une fois ces coordonnées calculées, le logiciel Stellarium peut aller les demander au microcontrôleur.

# Microcontrôlleur

La platine de développement choisie est le Teensy 3.2. En effet il se programme simplement en C++ grâce à la plateforme Arduino et est de nombreuses librairies existent permettant de le programmer très rapidement.

![Teensy 3.2](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/Teensy3.2.jpg)

Côté matériel, il s'agit d'une platine comportant de nombreuses entrées sorties dont plusieurs bus I2C, SPI et UART. Un port USB configurable très pratique pour s'interfacer avec un PC et une horloge à 72MHz. Cette horloge permet d’exécuter beaucoup de code rapidement ce qui est intéressant pour notre projet. Niveau matériel, la platine dispose aussi d'un module RTC et il suffit de souder un quartz et un pile afin d'avoir une rétention de l'heure.

[https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/Teensy32pinout.png](Teensy 3.2 Pinout)

Gros avantage aussi pour cette platine, même si toutes les E/S sont faites pour fonctionner en 3V3, les entrées sont tolérantes au 5V et il est donc possible de travailler si besoin avec des composant utilisant des bus sous 5V.

# Centrale Inertielle

La centrale inertielle de Invensense à été sélectionné pour son très bon rapport coût/performance. Ce composant semble être plus fait pour calculer l'orientation des téléphones que de faire du pointage d'étoile avec une précision à l’arc-seconde, mais suffira pour montrer que ce projet est fonctionnel.

![MPU-9250](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/MPU-9250.jpg)

Il est très intéressant car très simple d'utilisation. Outre la configuration de ses registres et la calibration ce composant s'interface très simplement avec un microcontrôleur. Il fournit les données d'accélération sur les 3 axes, d'accélération en rotation sur 3 axes, et un deuxième composant, gravé dans sur le même wafer de silicium intègre un magnétomètre 3 axes.

En câblant simplement une alimentation 3.3V et un bus I2C, il est possible d'aller lire les mesures sur ces 9 axes. De plus la construction en un seul bloc permet de s'affranchir d'avoir à aligner mécaniquement les capteurs si ils étaient séparés et qu'il fallait les intégrer.

# Récépteur GPS

Le récepteur GPS est tout ce qu'il y a de plus banal. Un petit module GPS avec une sortie série TTL utilisant le protocole NMEA0183. Ce récepteur n'a pas été choisi pour une raison de performance, mais bien pour une raison de banalité et de simplicité d'opération.

![GPS](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/NEO7-GPS.jpg)

# Système de coordonnées

Afin de calculer la direction pointée, nous devons réaliser les opération suivantes:
- Calculer les quaternions en utilisant l'algorithme de Mahony & Madgwick
- Calculer les angles d'Euler
- Calculer le jour julien, et l'heure sidérale locale
- Calculer l’ascension droite et la déclinaison

## Calcul du jour julien, de l'heure sidérale GMT et de l'heure sidérale locale

Pour le calcul du jour julien, nous aurons besoin de : 
YYYY : L'année courante (de notre calendrier Grégorien)
MM : Le numéro du mois courant
DD : Le numéro du jour dans le mois

```c_cpp
 if (MM < 3) {
    MM = MM + 12;
    YYYY = YYYY - 1;
  }

  int A = int(YYYY / 100);
  int B = 2 - A + int(A / 4);
  int C = int(365.25 * YYYY);
  int E = int(30.6001 * (MM + 1));
  double JD0 = B + C + E + DD + 1720994.5; 
  //JD0 (Julian Date) représente la date en jour julien au minuit précédent.
  //Le chiffre se termine en .5 car par convention, le jour julien est défini 
  //en prenant comme origine l'heure de midi chaque jour.
```

Pour le calcul de l'heure sidérale GMT, nous aurons besoin de:
- hh : L'heure GMT (donnée par le GPS ou l'horloge RTC)
- mm : Les minutes de l'heure GMT
- ss : les secondes de la minute courante

```c_cpp
//GMT sideral time
  double UT = hh + mm / 60 + ss / 3600; //GMT time in decimal hour
  double JD = JD0 + UT / 24;

  double D = JD - 2451545.0;
  double D0 = JD0 - 2451545.0;
  double T = (JD - 2451545.0) / 36525.0;
  //double TO = 6.697374558 + (2400.051336 * T) + (0.000025862 * T * T) + (UT * 1.0027379093);
  double TO = 18.697374558 + 24.06570982441908 * D;
  TO = fmod(TO, 24);
  //TO représente l'heure sidérale de greenwhich en heures décimales
  //c'est à dire que pour 6h15, l'heure TO équivalente sera 6,25
```

Finalement, étant donné que l'observateur ne se situe probablement pas sur le méridien de Greenwhich, il faut calculer l'heure sidérale locale. Pour ce faire rien de plus simple, étant donné qu'une journée est représentée par 24 heures et que la terre tourne de 360 degrés sur un tour, on ajoute une heure pour 15 degrés de longitude.

```c_cpp
  double LST = TO + (lonE / 15.0);
  LST = fmod(LST, 24);
  //L'heure sidérale locale en heure décimale
```

## Calcul des Quaternions et angles d'Euler

Les algorithmes de fusion de données pour centrales inertielles disponibles publiquement sont encore assez rare, mais tout de même performant. Leur limitation se site dans le fait que des algoritmes plus performant vont avoir des méthodes de compensation en température ou de rejection continue de perturbations electromagnétiques que les algorithmes open source n'ont pas. Je ne sais pas rentrer dans les détails de l'algorithme open source utilisé, mais une bonne description est disponible ici : Afin de http://www.olliw.eu/2013/imu-data-fusing/

Cet algorithme va calculer les 3 angles d'Euler, Yaw, Pitch, Roll qui nous servirons de données d'entrées pour la suite. Pour cette application l'angle Roll ne sert à rien et peut être oublié dans le reste des calculs. L'angle Yaw représente l’azimut, et l'angle Pitch représente l'altitude ou élévation par rapport à l'horizon.

![Euler Angles](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/255px-Euler2a.gif)

## Conversion en coordonnées stellaires

Le calcul de l’ascension droite et de la déclinaison se font de la façon suivante. Il faut en premier lieu calculer la déclinaison, puis l’ascension droite.

Le calcul de la déclinaison utilise:
az : l'azimut, 0 au nord puis augmentant lorsque l'on tourne vers l'est
al : l'altitude ou l'angle par rapport à l'horizon
latN : la latitude de l'observateur, positive losqu'au nord de l'équateur
```c_cpp
  double sinDe = (sin(al) * sin(latN)) + (cos(al) * cos(latN) * cos(az));
  double de = asin(sinDe);
```

Le calcul de l’ascension droite se fait de la façon suivante:
az : l'azimut, 0 au nord puis augmentant lorsque l'on tourne vers l'est
al : l'altitude ou l'angle par rapport à l'horizon
latN : la latitude de l'observateur, positive losqu'au nord de l'équateur
de : Déclinaison
LST : heure sidérale locale

```c_cpp
  double cosHA = (sin(al) - (sin(latN) * sin(de))) / (cos(latN) * cos(de));
  double ha = acos(cosHA);
  if (sin(az) > 0) {
    ha = 2 * PI - ha;
  }
  ha = ha / (2 * PI) * 24; //calculate the hour angle in decimal hours

  //Now we can convert the hour angle into Right Ascention
  double ra = lst - ha;
  if (ra < 0) {
    ra = ra + 24;
  }
  return ra; //this is the right ascention
```

L’ascension droite et la déclinaison servent de repère pour les objets célestes. L'origine de ce repère est le croisement de l'équateur céleste et du point vernal.

![RaDec](https://raw.githubusercontent.com/ddieffen/IMUforBinoculars/master/Wiki/Ra_and_dec.png)

# Stellarium et Protocole LX200

Afin de communiquer avec le logiciel Stellarium, le protocole LX200 est utilisé. Le plug-in se charge d'envoyer sur le port série les commandes #:GR# et #:GD#. Il espère une réponse du télescope contenant l’ascension droite et la déclinaison. Ici le Teensy est programmé pour répondre comme si il était un télescope, ainsi Stellarium affiche la direction pointée.

![LX200](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/LX200.gif)

Cet échange se fait au moyen d'une liaison série. Dans notre cas le microcontrôleur est configuré pour que le port usb soit reconnu comme un port série à 9600 bps.
