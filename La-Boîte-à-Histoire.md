Bonjour, Voici la description de notre projet **Boîte à Histoire**, 

sur la droite vous avez accès à : 
- la liste du matériel nécessaire,
- le plan de montage

# La Boite-a-histoire

Il s'agit d'une boîte permettant d'imprimer des histoires courtes à l'aide d'une imprimante thermique, le tout géré par une carte arduino méga2560r3

Nous en sommes arrivés au 09/12/2017 à l'itération 5 après plusieurs évolutions  

Le programme s'appuie sur le travail mené par Giles Booth et la "dadaist poetry box" réalisée par Robottini (liens dans le fichier read.me).
Ainsi que sur le travail de Julien Devriendt alias "julanimtic" sur Github (liens dans le fichier read.me)

La version de base de Julanimtic a été modifiée et réadaptée en novembre et décembre 2017 par les membres du Technistub, FabLab associatif à Mulhouse. 
Les Contributeurs sont : 
- Vincent Sahler,
- Bertrand Sahler,
- Guillaume Strub,
- Christophe de Sabbata (mail : christophe(at)technistub.org )

Ce projet a été commenté et documenté par Christophe de Sabbata (merci de votre indulgence quand aux fautes orthographes et de grammaires pouvant subsister).
La maquette de travail a également été réalisé par Christophe.

Dans le cadre d'un projet avec la Médiathèque de Mulhouse, nous avons préparés et co-animés avec le personnel de la Bibliothèque un atelier où des enfants on pu participer à la décoration et l'assemblage des boites à histoires, mais également au montage électronique, afin de faire 7 boîtes pour chacune des 7 bibliothèque de l'agglomération de Mulhouse, elles ont reçu le nom officiel de "Textes en boîte"

Le fichier de découpe laser au format .SVG, est optimisé (pas de double passage du laser) et prévu pour du contreplaqué d'épaisseur 5mm.
Les traits de découpes sont en 0.01mm d'épaisseur, et les traits de gravures sont à partir de 0.2mm (mais comme il y a juste des cercles pour créer un léger renfoncement pour les têtes des vis les cercles noirs seront en gravure).
Nous avons utilisé des vis à têtes fraisées PZ1 de diamètre 3mm par longueur 16mm.

La jonctions des différentes faces est faites en utilisant des tasseaux de sapin de 13*13mm :
- 4 pièces de 114mm de long,
- 4 pièces de 190mm de long,
- et 4 pièces de 64mm de long.

Les lignes de découpes étant des lignes très fines elles ne sont pas visible dans l'aperçu Github, mais y sont bien présente.


Pour utiliser le fichier bahV5.ino il vous faudra avoir les librairies suivante sur votre IDE Arduino : 
- Adafruit Thermal Printer Library : https://github.com/adafruit/Adafruit-Thermal-Printer-Library ecrite par Limor Fried/Ladyada pour Adafruit Industries, avec la contribution de la comunauté open source. Basé sur la librairie Thermique originale de bildr.org sous licence MIT, all text above must be included in any redistribution.
- SD : inclus dans l'IDE arduino (dans certains cas il peut être nécessaire de modifier certains paramètre en fonction des cartes arduino utiliser, se référer à la documentation du datalogger Adafruit)
- RTClib : disponible sur le Github : https://github.com/adafruit/RTClib
- SPI : inclus dans l'IDE arduino
- Wire : inclus dans l'IDE arduino
- Software Serial : inclus dans l'IDE arduino

Ce programme est placé sous licence Creative Commons NC-BY-SA : https://creativecommons.org/licenses/by-nc-sa/2.0/fr/

Il vous faudra également préparer une carte SD selon les indications suivantes : 
- La carte SD (obligatoirement formaté en FAT32) doit impérativement contenir un fichier nommé index.txt enregistré au format UTF8 (avec notepad++ par exemple).
- Le fichier index contiendra une ligne par histoire sur le modèle suivant :
           chat.txt;Mon Chat;auteur inconnu;Oeuvre sans nom;2007      (fichier.txt;Titre;Auteur;Oeuvre;Date)
- La date ne doit comporter que l'année
- La première ligne du fichier index.txt doit être laissée vide.
- Chaque histoire doit être placée sur la carte SD au format .txt en encodage UTF8 (avec notepad++) en respectant un nom de fichier de 8 caractères maxi (sans accents dans le nom du fichier)

Les histoires peuvent comporter les accents suivants : é, è, ê, ë, à, ä, â, ù, û, ü, ô, ö, î, ï, ç

D'autres types d'accents peuvent être rajoutés en modifiant le programme.

Les E dans l'O sous la formes littéraire doivent être remplacé manuellement par un o suivi du e.

Les lettres accentuées en Majuscules ne sont pas remplacées, il conviendra soit d'utilisé le carractère accentué en minuscule, soit la lettre non accentuée en majuscule.

Les virgules, apostrophes, points, point d'exclamation et d'intérrogations sont interprété nativement en UTF8.

Les ! et ? ne doivent pas être précédés d'un espace.

Les symboles monétaire, les & ~# [ ] { } $ £ µ * %  sont à remplacer par leur forme littéraire.

Les guillemets « et » doivent être remplacés par la forme "   , de même que ’ (apostrophe en forme de virgule) sera remplacé par '

Veuillez à prévoir une pagination de 32 caractères maximum par ligne (espaces et caractères de césure compris) pour une meilleur lisibilité.

Avant le transfert vers la carte arduino (avec le module shield installé et câblé + la pile insérée et la carte SD en place), juste après le versement du programme dans l'arduino, ouvrez le moniteur série de l'IDE arduino, réglez-le sur 9600baud avec la case "Défilement" automatique cochée ainsi que le mode "Les deux, NL et CR" sélectionné.
Cela vous permettra de surveiller d'éventuels problèmes lors du premier démarrage du votre boite à histoires.

Si vous souhaitez personnaliser certains textes d'impression contenue directement dans ce programme (messages, nom de la boite à histoires, nom de la bibliothèque, de la signature) gardez à l'esprit qui vous faudra prendre en compte les caractères accentués directement, remplacez alors les caractères accentués :  
- é par \x82
- è par \x8A
- ê par \x88
- ë par \x89
- à par \x85
- ä par \x84
- â par \x83
- ù par \x97
- û par \x96
- ü par \x81
- ô par \x93
- ö par \x94
- î par \x8C
- ï par \x8B
- ç par \x87

Pour l'assemblage, il vous faudra suivre le plan de montage, mais également le site Adafruit pour assembler le module Datalogger : https://learn.adafruit.com/adafruit-data-logger-shield/installing-the-headers#

Belles réalisations à tous.

Pour le TechniStub, Christophe
- By TechniStub ©2017

PS : si vous constatez des erreurs, merci de nous le signaler.

Edit : schéma en cours de réalisation, revenez rapidement pour le voir