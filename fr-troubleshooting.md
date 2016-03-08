Fichier autorisations: platform/android/AndroidManifest.xml, 
ajouter les permissions dans la balise "manifest"

Autorisation accès caméra, avec getUserMedia:
```<uses-permission android:name="android.permission.CAMERA" />```

Autorisations géolocalisation:
```<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_LOCATION_EXTRA_COMMANDS" />```

Ignorer la blacklist des GPU:
  - Installer Crosswalk Cordova
  ionic browser add crosswalk
  - Créer un fichier 'xwalk-command-line' dans platforms/android/assets,
  et y insérer la ligne 'xwalk --ignore-gpu-blacklist'

Essayer de mettre a jour WebView

Si 'android run android' échoue sur un 'timeout error', éditer platforms\android\cordova\node_modules\q\q.js
Chercher 'var timeoutId', changer le dernier paramètre de l'appel 'setTimeout', 'ms', à 10 000 000.

Après avoir installé Crosswalk, si 'ionic run android' échoue:
"INSTALL_FAILED_VERSION_DOWNGRADE",
désinstaller l'app du device avant de 'ionic run android'.