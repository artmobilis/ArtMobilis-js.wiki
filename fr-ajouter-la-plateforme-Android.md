###Ajouter la platforme Android:
ionic platform add android

###Ajouter Crosswalk:
ionic browser add crosswalk

###Ajouter le plugin Cordova screen-orientation:
cordova plugin add cordova-plugin-screen-orientation

###Ajouter les autorisations
Ajouter ces lignes au fichier "platform/android/AndroidManifest.xml", dans la balise "manifest":
`<uses-permission android:name="android.permission.CAMERA" />`
`<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />`
`<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`
`<uses-permission android:name="android.permission.ACCESS_LOCATION_EXTRA_COMMANDS" />`

###Ignorer la blacklist des GPUs avec Crosswalk:
Créer un fichier 'xwalk-command-line' dans platforms/android/assets, et y insérer la ligne 'xwalk --ignore-gpu-blacklist'

Voir [troubleshoothing](https://github.com/artmobilis/ArtMobilis-js/wiki/fr-troubleshooting) si des soucis persistent.


