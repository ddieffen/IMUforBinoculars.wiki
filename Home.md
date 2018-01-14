Welcome to the IMUforBinoculars wiki!

# Principe général

L'idée générale est d'aider à pointer une paire de jumelles vers le ciel afin d'identifier assez rapidement les étoiles et autres objets que l'on observe dans le ciel.
Cette idée fut initiée en 2008 lors d'un projet fait à l'école avec deux de mes collègues. A cet époque nous l'avions appelé le StarPointer car nous attachions les gyromètres au bout de la main de l'utilisateur.

Pour ce projet, un capteur MPU-9250 est utilisé, il permet de mesurer les accélérations linéaires, les accélérations en rotation, et le champ magnétique environnant. Une fois calibrés ces capteurs transmettent leurs mesures sur un bus I2C. Ces mesures sont ensuite interprétées par un algorithme de fusion de données qui à pour rôle d'intégrer les accélérations en rotation, et de corriger l'angle estimé en utilisant le vecteur gravité et le vecteur nord magnétique.

Le GPS n'est utilisé qu'a la mise en route du système afin de mettre à jour la position et l'heure du microcontrôleur. Cette position et heures sont stockés. Une horloge RTC se charge de maintenir le système à l'heure, même hors tension, et la position est stockée en mémoire EEPROM.

Afin de transmettre des coordonnées de la direction pointée au logiciel Stellarium, il faut calculer l'heure sidérale locale et par un changement de repère on peut en déduire l’ascension droite et la déclinaison. Une fois ces coordonnées calculées, le logiciel Stellarium peut aller les demander au microcontrôleur.

# Microcontrôlleur

La platine de développement choisie est le Teensy 3.2. En effet il se programme simplement en C++ grâce à la plateforme Arduino et est de nombreuses librairies existent permettant de le programmer très rapidement.
Côté matériel, il s'agit d'une platine comportant de nombreuses entrées sorties dont plusieurs bus I2C, SPI et UART. Un port USB configurable très pratique pour s'interfacer avec un PC et une horloge à 72MHz. Cette horloge permet d’exécuter beaucoup de code rapidement ce qui est intéressant pour notre projet. Niveau matériel, la platine dispose aussi d'un module RTC et il suffit de souder un quartz et un pile afin d'avoir une rétention de l'heure.

# Centrale Inertielle

# Récépteur GPS

# Systeme de coordonnées

# Stellarium et Protocole LX200

