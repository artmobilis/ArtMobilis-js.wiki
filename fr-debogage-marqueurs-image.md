# Outils de débogage
1. Pour lancer le mode débogage, il faut mettre
var _debugMatches=true; dans JourneySceneSvc.js dans la librairie [ArtMobilis-js-ngmodules](https://github.com/artmobilis/ArtMobilis-js-ngmodules)
2. Lancer l'application, les coins doivent apparaitre en rouge
3. Ajouter un marqueur image, son channel et un PoI corresponadant à votre position courante (voir [création de parcours](https://github.com/artmobilis/ArtMobilis/wiki/fr-parcours-cr%C3%A9ation---r%C3%A9sum%C3%A9))
4. En montrant le marqueur devant la caméra vous devriez obtenr l'interface suivante:
![](https://github.com/artmobilis/ArtMobilis/blob/master/images/ExempleClose.jpg)
 * Au milieu: l'image courante et les coins en rouge
 * En haut à droite: l'image utilisée en taille réelle pour la détection de coins et les coins en rouge
 * En haut à gauche: les images floutées correspondant à chaque niveau et les coins matché en bleu
 * Les segments liant les coins matchés en bleu
 * En bas à droite: le résultat d'apprentissage, les différents niveaux d'image et les coins détectés par ordre d'importance (rouge: coin fort, vert coin plus faible)
 * En bas à droite: les temps de calcul
5. Voici une autre capture d'écran avec marqueur d'image plus loin pour voir l'effet des niveaux
![](https://github.com/artmobilis/ArtMobilis/blob/master/images/ExempleFar.jpg)

# Notes
[Editeur de marqueurs aruco](http://terpconnect.umd.edu/~jwelsh12/enes100/markergen.html)