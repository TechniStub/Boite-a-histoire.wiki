# Plan de montage 

- préparez le carte Datalogger selon le mode opératoire d'Adafruit : https://learn.adafruit.com/adafruit-data-logger-shield/installing-the-headers


En vous aidant du dessin ci dessous : 
- placer la résistance de 10Kohms entre la pin identifié 2 sur le haut de la carte et la pin de masse du connecteur ICSP.

- utilisez 2 zones de la carte Datalogger pour placer un regroupement des +5V à gauche, et des masses à droite.

- connectez les fils vert, jaune, et noir entre l'imprimante et la carte Datalogger.

- faite de même avec les fils rouge et noir entre l'imprimante et la carte.

- reliez un fils de la zone des +5V vers la pin identifiée 5V sur la carte.

- reliez un fil rouge entre la borne identifiée "NO" du bouton poussoir et la zone des +5V de la carte.

- reliez un fil rose (ou d'une autre couleur) entre la borne identifiée "C" ou "COM" du bouton poussoir et le point commun entre la résistance de 10KOhm et la pin identifiée 2.

- reliez un fil noir entre la borne identifiée "-" du bouton poussoir et la zone des masses de la carte (masse du voyant).

- reliez un fil gris entre la borne identifiée "+" du bouton poussoir et la pine identifié 3 en haut de la carte (alimentation du voyant).

- enfin reliez les bornes + et - venant du transformateur d'alimentation (utilisez un multimètre ou un testeur) vers les zones +5V et masse de la carte.

