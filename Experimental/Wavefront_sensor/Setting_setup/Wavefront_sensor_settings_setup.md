# Explication du wavefront sensor

## Coefficiant de Zernike

![alt text](image.png)

- Le Z5 est une mesure du défocus :

![alt text](image-1.png)

- Cependant Z5 dépend linéairement à la taille de la pupille utiisée pour fit les coefs de Zernike. Il faut donc **FIXER LA TAILLE DE LA PUPILLE** avant la mesure.

## Settings :

### Camera settings :

![alt text](image-6.png)

### Pupil Definition :

![alt text](image-5.png)

- Important de décocher "Use Beam Width". Définir une taille de pupille plus petite que la taille de la caméra choisie. Fixe ensuite.

### MLA/Wavefront :

![alt text](image-4.png)

- Important d'enlever la case cancel average wavefront tilt. Il faut corriger de manière clean le tilt entre les optiques pour faire qqchose.

### Zernike Fit :

![alt text](image-3.png)

### Miscalleneous :

![alt text](image-2.png)

## Setup :

- Pour le setup, il faut penser à : 
    - Mettre le WFS proche de la source, le plus possible !
    - Mettre le WFS sur XY et un miroir avant sur XY
    - Tube avec iris pour le WFS. Utile pour corriger le tilt grossièrement et tuer la lumière ambiante
    - Rajouter de nouvelles optiques seulement après avoir aligné correctement sur la source. Une par une.
    
