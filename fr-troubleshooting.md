Fichier autorisations: platform/android/AndroidManifest.xml,
ajouter les permissions dans la balise "manifest"

Autorisation accès caméra, avec getUserMedia:
<uses-permission android:name="android.permission.CAMERA" />

Autorisations geolocalisation:
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_LOCATION_EXTRA_COMMANDS" />

Ignorer la blacklist des GPU:
  1 - Installer Crosswalk Cordova
    ionic browser add crosswalk
  2 - Créer un fichier 'xwalk-command-line' dans platforms/android/assets,
  et y insérer la ligne 'xwalk --ignore-gpu-blacklist'


Essayer de mettre a jour WebView

Si 'android run android' echoue sur un 'timeout error'
Editer platforms\android\cordova\node_modules\q\q.js
Chercher 'var timeoutId', changer le dernier parametre de l'appel 'setTimeout',
'ms', à 10 000 000.