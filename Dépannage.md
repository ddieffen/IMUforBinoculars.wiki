# Pas de communication avec le MPU-9250

- Vérifier que le capteur est bien alimenté et qu'il y a bien 3V3 entre les bornes GND et VDD de la platine
- Vérifier qu'il y à bien une résistance de pull-up entre VDD et les pin de connexion du bus I2C. La valeur devrait être entre 3 kOhms et 5 kOhms. Par défaut les résistances sur la platine MPU-9250 sont de 10 kOhms ce qui est légèrement trop grand, j'ai donc soudé sur le Teensy deux autres résistances de 10 kOhms afin d'abaisser l’impédance de la ligne à 5 kOhm par rapport au 3V3.

Sur la photo ci-dessous, on peut voir que les tensions SDA et SCL mettent beaucoup trop de temps à monter. Ceci est du au fait que la capacitance de la ligne est trop élevée (câble trop long) par rapport aux résistances de pull-up.

![Trop de capacitance](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/DS1Z_QuickPrint26.png)

En raccourcissant le câble et en abaissant la valeur de la résistance de pull-up, on obtiens des temps de montée vraiment plus propres. Pour un bon fonctionnement, la tension sur les lignes SDA et SCL doivent ressembler plus à la photos ci-dessous.

![Bon temps de réaction I2C](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/DS1Z_QuickPrint27.png)

# Pas de communication avec le GPS

- Le GPS communique au moyen d'une liaison série asynchrone TTL. Les données sont échangées à 9600 bps sur cette ligne, le port série utilisé dans le Teensy doit donc être configuré pour fonctionner à 9600 bps, il faut vérifier cela dans le setup.

Par défaut le port série communique à 9600 bps, le signal sur le port TX du GPS, ou sur le pin GPIO0 ou RX1 du Teensy doit ressembler à la capture d'écran ci-dessous.

![UART-GPS](https://github.com/ddieffen/IMUforBinoculars/raw/master/Wiki/GPS-TTL-UART.png)

Avec le trigger de oscilloscope déclenchant sur un start du signal de l'UART, on voit qu'il arrive bien à décoder la trame au format ASCII : "$GPRM"