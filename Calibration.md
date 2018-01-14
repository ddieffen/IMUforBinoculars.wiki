# Idée générale

Le capteur MPU-9250 est calibré en usine. Les calibrations vont servir à définir un offset et un gain permettant de transformer les grandeur mesurées en G ou les accélérations, en degrés/secondes pour les vitesses angulaires et en Gauss pour le champ magnétique.

De plus le capteur est doté d'une fonction d'autocalibration. Pour ce faire, les capteurs inertiels sont excités en interne et leur valeurs lues. Le magnétomètre est lui aussi excité par un courant et ses valeurs lues pour calibration.

Cependant pour que les capteurs fournissent une bonne information, il faut procéder à un étalonnage supplémentaire. A chaque allumage on procède donc de la sorte : 
- Sans qu'aucun mouvement ne soit appliqué aux accéléromètres et gyromètres, un test d'autocalibration est effectué
- Ensuite on va bouger le magnétomètre dans toutes les directions afin de mesurer l'amplitude et la moyenne des mesures du flux magnétique. Ces valeurs sont ensuite utilisées pour étalonner proprement les valeurs issues du magnétomètre.

# Calibration du magnétomètre

# Calibration de l'accéléromètre

# Calibration du gyromètre