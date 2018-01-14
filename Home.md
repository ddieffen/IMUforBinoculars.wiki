Welcome to the IMUforBinoculars wiki!

# Principes général

L'idée générale est d'aider à pointer une paire de jumelles vers le ciel afin d'identifier assez rapidement les étoiles et autres objets que l'on observe dans le ciel.
Cette idée fut initiée en 2008 lors d'un projet fait à l'école avec deux de mes collègues. A cet époque nous l'avions appelé le StarPointer car nous attachions les gyromètres au bout de la main de l'utilisateur.

Pour ce projet, un capteur MPU-9250 est utilisé, il permet de mesurer les accélérations linéaires, les accélérations en rotation, et le champ magnétique environnant. Une fois calibrés ces capteurs transmettent leurs mesures sur un bus I2C. Ces mesures sont ensuite interprétées par un algorithme de fusion de données qui à pour rôle d'intégrer les accélérations en rotation, et de corriger l'angle estimé en utilisant le vecteur gravité et le vecteur nord magnétique.

Le GPS n'est utilisé qu'a la mise en route du système afin de mettre à jour la position et l'heure du microcontrôleur. Cette position et heures sont stockés. Une horloge RTC se charge de maintenir le système à l'heure, même hors tension, et la position est stockée en mémoire EEPROM.

Afin de transmettre des coordonnées de la direction pointée au logiciel Stellarium, il faut calculer l'heure sidérale locale et par un changement de repère on peut en déduire l’ascension droite et la déclinaison. Une fois ces coordonnées calculées, le logiciel Stellarium peut aller les demander au microcontrôleur.

# Centrale Inertielle

# Récépteur GPS

# Systeme de coordonnées

# Stellarium et Protocole LX200

