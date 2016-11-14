### Installer nodejs

Voir : https://nodejs.org/en/

### Installer le Android sdk

Voir : http://developer.android.com/sdk/installing/index.html

Apres installation, lancer "sdk manager" en administrateur pour selectionner sa version d'android (4.5 par exemple).

_Under "Extras", Make sure you have "Android Support Repository" and "Google Repository" downloaded._

### Installer ionic

`npm install -g cordova@6.2.0`

`npm install -g ionic@1.4.3`

`npm install -g bower`

`npm install -g gulp`

### Cloner les dépots

`git clone https://github.com/artmobilis/ArtMobilis-js`

`git clone https://github.com/artmobilis/ArtMobilib-js`

`git clone https://github.com/artmobilis/ArtMobilis-js-ngmodules`

`git clone https://github.com/artmobilis/ArtMobilis-examples`

### Installer les dépendances nodejs

Aller dans le dossier ArtMobilis-js et lancer : 

`npm install`

### Installer les librairies

Aller dans le dossier ArtMobilis-js et lancer : 

`bower install`

Celui ci devrait demander quelle version de "libgif" et "three.js" installer. Lui dire : 

  - libgif-js#8c044e1
  - three.js#r73

### Ajouter la plateforme Android:

Aller dans le dossier ArtMobilis-js et lancer : 

`ionic platform add android`

### Tester dans un navigateur web

Aller dans le dossier ArtMobilis-js et lancer : 

`ionic serve`

_Meilleure performance sur chrome que sur firefox avec la webcam_

### Compiler:

Aller dans le dossier ArtMobilis-js et lancer : 

`ionic build android`

### Exécuter directement sur le device

`ionic run android`

Android version 4. 5. en fonction de la version android installée sur mobile.

### Debug sur chrome

`chrome://inspect`

### Tags

Utilisation tag Arucco (voir fichier Json marker)

Créer et imprimer un Tag marqueur : http://terpconnect.umd.edu/~jwelsh12/enes100/markergen.html

### Note
Voir [troubleshoothing](https://github.com/artmobilis/ArtMobilis-js/wiki/fr-troubleshooting) si des soucis persistent.