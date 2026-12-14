# Tentative d'alignement du WFS :

## Description du setup :

![alt text](image.png)

- J'envoie un laser He-Ne dans une fibre SM adaptée. La sortie de la fibre a NA = 0.14. Elle arrive dans un doublet achromatique AC-254-040 pour être collimaté (vérifié à la shear plate et au WFS, ok). 

- Un premier miroir M1 à 1m

- Un second miroir M2 1m30

- Une iris I1 à 1m40

- Une platine "4 axes" P1 : X,Y, $\theta_X$ et $\theta_Y$ à 2m

- Une platine "5 axes" P2 : X,Y,Z, $\theta_X$ et $\theta_Y$ à 2m10

- Un miroir M3 à 2m40

- Le WFS à 2m50, sur une platine 2 axes X,Y

## Ma procédure

### 1 : La source

- Je règle d'abord ma source laser. Elle est collimatée mais pas parfaitement droite/stable en hauteur. J'utilise M1 et M2 pour m'assurer qu'à partir de M1, le faisceau garde la même hauteur. Je ne touche plus à M1 et M2. Voilà mon faisceau sur le WFS après cette étape :

![alt text](image-1.png)

- J'ai centré mon faisceau grâce à la platine du WFS. J'ai tué le tilt (Z2 et Z3) du faisceau grâce à M3. 

- Je centre l'iris sur le centre du faisceau grâce au WFS.

### 2 : Retour inverse

- Je veux définir un retour inverse de la lumière à l'infini. Je place un beamsplitter à un angle aléatoire (vers 30°) juste après l'iris. Je place un miroir temporaire juste avant M3, qui réfléchit mon faisceau vers la source. J'utilise ce miroir pour renvoyer le laser précisement dans la source. Quand c'est le cas, je règle mon beamsplitter pour qu'il renvoie mon faisceau la ou je le veux, sur une cible, qui sera mon repère de retour inverse de la lumière.

- Je peux enlever mon miroir temporaire.

### 3 : Tilt et position P1

Je veux regler la position de la première optique, qui va être mon asphèrique 37-424 de chez Edmunds. Elle est dans un tube adapté, face bombé à l'infini, vers la source. Je commence par la centrer approximativement. Ensuite je la retourne et la visse. Sa face plate reflete le faisceau. Le beam splitter envoie le retour de la lumière vers la cible. Je règle précisemment. J'ai élimminé le tilt. Je dois maintenant centrer proprement mon optique. Pour cela, grâce à mon iris centré précisemment, je la ferme au maximum. Je vois alors sur mon wavefront sensor un faisceau, qui correspond à la diffraction de l'iris à travers ma 37-424. Ce ne sont pas encore des anneaux car mon iris est vraiment fermé au maximum. En centrant la tâche de diffraction, on obtient un faisceau sans tilt au WFS :

![alt text](image-2.png)

Je peux retourner à nouveau mon optique pour vérifier le tilt. Il n'y en a pas. réglage de position et tilt sont globalement indépendant sur les platines.

### 4 : Tilt et position P2 

Je reproduis cette stratégie pour ma C330-TMD de chez thorlabs. Ses deux faces bombées ne permette pas de supprimer le tilt avec retour inverse. Cependant, j'ai vissé une plan-convexe quelconque, face platte à l'infini, pour supprimer le tilt. 
J'utilise à nouveau l'iris I1 pour centrer ma C330. En la fermant/l'ouvrant, je vois alternativement défiler la tâche d'interference de mon iris (iris plutôt fermée) et un anneaux en transition, correspondant au moment ou mon faisceau clip dans ma C330. Je centre l'un sur l'autre. Voilà ce que j'obtiens :

![alt text](image-3.png)

### 5 : Alignement final 

Quand je monte mes 2 optiques simultanement, elles ne sont pas l'une en face de l'autre. Certes, une petite différence est très marquée dans le faisceau qui se propage, étant donné les fortes focales. Je règle le focus, et je reprends la postion avec disons X et Y de P2. Sur le WFS, je vois une spot Gaussien si je ferme à fond l'iris ! Par contre, dès que je l'ouvre, mon faisceau est complétement abérrant. Il est globalement maximum sur un anneau autour de mon centre. Le comportement est moins horrible quand je mets 2 C33O l'une en face de l'autre. Mais globalement, seul ce qui est autour de mon centre de mes optiques ressort Gaussien.

Mon but était de vérifier que j'allais bien à la diffraction avec ces optiques, et que j'allais avoir un joli spot pour exciter des QD nanométiques proprement dans une cavité. 