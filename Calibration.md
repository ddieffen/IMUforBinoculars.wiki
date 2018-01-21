# Idée générale

Le capteur MPU-9250 est calibré en usine. Les calibrations vont servir à définir un offset et un gain permettant de transformer les grandeur mesurées en G ou les accélérations, en degrés/secondes pour les vitesses angulaires et en Gauss pour le champ magnétique.

De plus le capteur est doté d'une fonction d'autocalibration. Pour ce faire, les capteurs inertiels sont excités en interne et leur valeurs lues. Le magnétomètre est lui aussi excité par un courant et ses valeurs lues pour calibration.

Cependant pour que les capteurs fournissent une bonne information, il faut procéder à un étalonnage supplémentaire. A chaque allumage on procède donc de la sorte : 
- Sans qu'aucun mouvement ne soit appliqué aux accéléromètres et gyromètres, un test d'autocalibration est effectué
- Ensuite on va bouger le magnétomètre dans toutes les directions afin de mesurer l'amplitude et la moyenne des mesures du flux magnétique. Ces valeurs sont ensuite utilisées pour étalonner proprement les valeurs issues du magnétomètre.

# Calibration du magnétomètre

Le but de la calibration du magnétomètre est de corriger les valeurs lues pour l'environnement ambiant comme un courant électrique proche ou un morceau de métal qui viendraient perturber la lecture.

Le but est de faire une lecture des mesures pendant que la personne effectue des mouvements en huit dans l'espace. Le but de ces mouvements est de pouvoir connaitre la sensibilité du capteur dans toutes les directions. Si on met ce relevé brut sur un graphique, on obtiens cela:

![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/mangetoBrut.png)

En calculant les centres de toutes ces sphères, on peut calculer les valeurs d'offset de mesure pour chacun des axes. Une fois ces valeurs d'offset retirées, on obtiens des mesures comme cela:

![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/mangetoCentr%C3%A9s.png)

On peut comprendre pourquoi dans le premier cas, des mesures non calibrées donnerons des résultats inutiles. Il reste maintenant à calculer l'excentricité de ces ellipses pour les corriger et en faire des sphères.

La dernière étape de la calibration consiste à mettre toutes les amplitudes à la même échelle. Cela à pour effet de rendre la réponse des 3 capteurs plus rondes et moins elliptique.

![](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/mangetoNorm.png)

Le fichier de calibration qui à servi d'exemple pour faire ces courbes est disponible ici dans le dossier /Wiki/magnetoCalibration.xlsx

# Calibration de l'accéléromètre

# Calibration du gyromètre