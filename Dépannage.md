# Pas de communication avec le MPU-9250

- Vérifier que le capteur est bien alimenté et qu'il y a bien 3V3 entre les bornes GND et VDD de la platine
- Vérifier qu'il y à bien une résistance de pull-up entre VDD et les pin de connexion du bus I2C. La valeur devrait être entre 3 kOhms et 5 kOhms. Par défaut les résistances sur la platine MPU-9250 sont de 10 kOhms ce qui est légèrement trop grand, j'ai donc soudé sur le Teensy deux autres résistances de 10 kOhms afin d'abaisser l’impédance de la ligne à 5 kOhm par rapport au 3V3.


