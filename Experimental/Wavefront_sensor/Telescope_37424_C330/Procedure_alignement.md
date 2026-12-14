# Alignement Telescope_37-424_C330 sur le WFS :

Voir [procedure_alignement_base](../37_424_C330/Wavefront_sensor_setup_explanation.md) pour les détails

## Setup et différence avec le précédent :

Photo du setup : 

![alt text](image.png)

- Changement avec [le précédent](../37_424_C330/Wavefront_sensor_setup_explanation.md) : 
    - WFS sur une monture tilt en plus de la platine en XY.

## Changement dans la procédure :

- On aligne position et tilt des 2 postes :
    - Pour le premier poste, le telescope dans l'Edmund, on utilise l'iris centrée proche de la fermeture et on se met en postion sur l'axe optique. C'est suffisant.
    - Pour le second poste, on regarde l'anneau en transmission de la C330 qui clip, et on centre l'intensité dessus à peu près.

- Ensuite, on met les 2 en même temps :
    - On change la postion de la C330 pour que le faisceau collimaté (en touchant le Z de la C330) parte à peu près droit. 
    - On colle le WFS derrière la C330
    - On tue le tilt induit grâce à la monture du WFS. On recentre grâce à la platine du WFS.

- On essaye de rattraper la position du centre du faisceau grâce à la postion de la C330. On rattrape au WFS après. Voilà ce qu'on obtient :

![alt text](image-1.png)

C'est considéré comme très joli. Zernike correspondant (echelle -0.3 / 0.3) :

![alt text](image-2.png)