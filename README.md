# Prototype-de-carrousel-de-stockage
Platine pour illustrer un stockage par carrousel pour un projet participant aux Olympiades de Sciences de l'Ingénieur

 * Le prototype est issu d'un projet pour les Olympiades de Sciences de l'ingénieur de 2026 au sein du lycée du VAL D'ARGENS.
 * Thème : L'ingéniérie au service de l'ART.
 * 
 * Les élèves ont décidé de créer une "un système de stockage et de gestion des vétures de spectacles" pour aider les costumiers à sélectionner
 * une véture adaptée à aux mensurations de l'acteur ainsi qu'spécificités du spectacle. 
 * La gestion de l'ensemble est assurée par un logiciel dédié, associé à une base de donnée, sur un PC qui communiquant avec le Carrousel.
 * Le logiciel, prototypé en python, permet de mesurer par IA les mensurations de l'acteur, faire un tri parmi les costumes présents dans le stockage
 * et proposer une sélection de costumes en stipulant les éventuelles retouches à faire. La base de donnée gère les spécificités des spectacle, 
 * les acteurs, les vétures, et les emplacements de stockage du CARROUSEL. 
 * Chaque véture est affectée à une puce RFID et la base de donnée mémorise la relation entre la véture et l'empacement dans lequel il est stocké 
 * Le logiciel communique donc, au carrousel, le numéro de l'emplacement afin que celui-ci achemine le costume vers la sortie.
 * Un lecteur RFID permet de scanner l'identifiant du costume pour le communiquer au PC https://wiki.seeedstudio.com/Grove_NFC/
 * 
 * Le prototype du carrousel utilise un système de poulies-courroie crantée motorisé par : 
 *    - Un motoréducteur POLOLU 25D avec Encoder 48 CPR (lecture des Fronts montant et descendant) https://www.pololu.com/product/4845 de réduction 4.4, 9.7, 20.4, 34, 47, 75 ou 99
 *    - La poulie motrice est directement montée sur la sortie du réducteur pas 5mm
 *    - Les emplacements sont directement fixés sur la courroie avec un pas constant : pas = 78 mm
 *    - Le driver moteur utilisé est un CYTRON MD10C [5-30V 10A 30A peak]  https://www.cytron.io/p-10amp-5v-30v-dc-motor-driver?srsltid=AfmBOopL8wo4XhBovAW7c69spitBg2_NNzqPwNzAIFX6wdxej3Pz3JK5 
 *    - Une barrière photoélectrique permet de réaliser la Prise d'origine Machine (POM) lors du premier démmarrage du µC correspondant à l'emplacement 1.
 *    - Un lecteur de puce RFID est disponible pour scanner les badges (simulant un costume) https://wiki.seeedstudio.com/Grove_NFC/
