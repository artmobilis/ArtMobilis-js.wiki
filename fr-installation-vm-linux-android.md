Voici une procédure permettant d'installer ce dont nous avons besoin afin de créer une vm sous linux.

Basée sur une Debian 8 mais ça devrait aussi le faire avec un Ubuntu ou autre.

Utiliser virtualbox ou autre.

**NOTE** : android toolkit prend beaucoup de place donc j'ai alloué 80 gigas de disque (lui seul avec ses libs prend environs 40 gigas).

# Installation de Debian
* Installer Debian avec le bureau de son choix.
* Installer git et sudo (sudo optionnel)

`apt-get install git sudo`

Si sudo a été installé, ajouter son utilisateur dans le groupe sudo.

`su`

`addgroup monutilisateur sudo`

Se reconnecter pour activer le groupe pour notre utilisateur.

## VirtualBox
**Note** : Si on s'en fout de virtualbox, on peut zapper cette partie.

Si nous créons la vm avec virtualbox, ajouter les "linux additions" (pour avoir le plein écran etc...).

Installer les outils nécessaires à la compilation : 

`sudo apt-get install build-essential module-assistant linux-headers-$(uname -r)`

Utiliser le menu "Devices" de virtualbox pour insérer le cd : "insert guest additions cd image..." (annuler l'avertissement qui apparait).

Ouvrir un terminal sur la vm et : 

`cd /media/cdrom0`

`sh VBoxLinuxAdditions.run`

Rebooter la vm si tout est ok, sinon lire les logs si il  y a eu une erreur.

Créer un snapshot virtualbox ;)

## Installation des outils nécéssaires
### Nodejs

Soit on utilise la procédure standard ici : https://nodejs.org/en/download/package-manager/

Soit on utilise un script qui décompresse seulement nodejs dans /opt : 

Le script suivant installe nodejs dans le dossier /opt (faire ce qu'il demande à la fin).

```bash
#!/bin/bash
 
# Script to install node.js on a Debian based machine.
# Author : ssm2017 Binder (s.massiaux) for ArtMobilis (http://artmobilis.net)
# Inspired by : https://blog.nraboy.com/2014/09/install-android-cordova-ionic-framework-ubuntu/
 
# =========================
# set your node.js version
NODEJS_VERSION="4.2.1"
# set your install path
INSTALL_PATH=/opt
# NOTHING SHOULD BE CHANGED UNDER THIS LINE
# =========================================
 
# exit on any error
set -e
 
# some variables to get messages in color
ColEscape="\033";
ColReset="${ColEscape}[0m";
ColRedF="${ColEscape}[31m";
ColGreenF="${ColEscape}[32m";
ColYellowF="${ColEscape}[33m";
 
# check if root
if [[ $EUID -ne 0 ]]; then
  echo -e ${ColRedF}"Error : This script must be run as root."${ColReset} 1>&2
  exit 1
fi
 
# x86_64 or i686
LINUX_ARCH="$(lscpu | grep 'Architecture' | awk -F\: '{ print $2 }' | tr -d ' ')"
 
NODE_X64_FILENAME="node-v${NODEJS_VERSION}-linux-x64"
NODE_X86_FILENAME="node-v{NODEJS_VERSION}-linux-x86"
NODE_DOWNLOAD_FOLDER="https://nodejs.org/dist/v${NODEJS_VERSION}"
NODE_FILENAME=""
 
if [ "${LINUX_ARCH}" == "x86_64" ]; then
  echo -e ${ColYellowF}"Your system is 64bits."${ColReset}
  NODE_FILENAME="${NODE_X64_FILENAME}"
else
  echo -e ${ColYellowF}"Your system is 32bits."${ColReset}
  NODE_FILENAME="${NODE_X86_FILENAME}"
fi
 
cd /tmp
 
echo -e ${ColYellowF}"Download the nodejs archive."${ColReset}
wget "${NODE_DOWNLOAD_FOLDER}/${NODE_FILENAME}.tar.gz" -O "nodejs.tgz"
 
echo -e ${ColYellowF}"Extract the nodejs archive."${ColReset}
tar zxf "nodejs.tgz" -C "${INSTALL_PATH}"
 
echo -e ${ColYellowF}"Rename the folder to \"node\"."${ColReset}
cd "${INSTALL_PATH}" && mv "${NODE_FILENAME}" "node"
 
echo -e ${ColYellowF}"Change ownership of the folder."${ColReset}
chown -R root:root "${INSTALL_PATH}/node"
 
echo -e ${ColYellowF}"Remove the archive."${ColReset}
cd /tmp
rm "nodejs.tgz"
 
echo "export PATH=\$PATH:${INSTALL_PATH}/node/bin" >> /root/.bashrc
 
echo -e ${ColGreenF}"Node.js installation complete.."${ColReset}
echo -e "=========================================="
echo -e "Now, add to your user's .bashrc file :"
echo -e "export PATH=\$PATH:${INSTALL_PATH}/node/bin"
echo -e "=========================================="
```
### Android framework
Le script suivant installe android framework dans le dossier /opt (faire ce qu'il demande à la fin).

**Note** : cette installation peut durer plus d'une heure, donc lancer le bouzin et en profiter pour aller faire des courses, prendre une douche et ranger l'appart... (faire  un footing aussi peut etre pas mal)

```bash
#!/bin/bash
 
# Script to install Android SDK on a Debian based machine.
# Author : ssm2017 Binder (s.massiaux) for ArtMobilis (http://artmobilis.net)
# Inspired by : https://blog.nraboy.com/2014/09/install-android-cordova-ionic-framework-ubuntu/
 
# ==================================
# set your Android SDK download path
# Latest Android Linux SDK for x64 and x86 as of 10-16-2015
ANDROID_SDK="http://dl.google.com/android/android-sdk_r24.4-linux.tgz"
# set your install path
INSTALL_PATH=/opt
# NOTHING SHOULD BE CHANGED UNDER THIS LINE
# =========================================
 
# exit on any error
set -e
 
# some variables to get messages in color
ColEscape="\033";
ColReset="${ColEscape}[0m";
ColRedF="${ColEscape}[31m";
ColGreenF="${ColEscape}[32m";
ColYellowF="${ColEscape}[33m";
 
# check if root
if [[ $EUID -ne 0 ]]; then
  echo -e ${ColRedF}"Error : This script must be run as root."${ColReset} 1>&2
  exit 1
fi
 
# x86_64 or i686
LINUX_ARCH="$(lscpu | grep 'Architecture' | awk -F\: '{ print $2 }' | tr -d ' ')"
  
# Update all software repository lists
apt-get update
  
cd /tmp
  
if [ "${LINUX_ARCH}" == "x86_64" ]; then
  echo -e ${ColYellowF}"Your system is 64bits."${ColReset}
  echo -e ${ColYellowF}"Installing 32 bits libraries."${ColReset}
  # Android SDK requires some x86 architecture libraries even on x64 system
  dpkg --add-architecture i386
  apt-get update
  apt-get install -qq -y libc6:i386 libgcc1:i386 libstdc++6:i386 libz1:i386
else
  echo -e ${ColYellowF}"Your system is 32bits."${ColReset}
fi
 
echo -e ${ColYellowF}"Download the Android SDK archive."${ColReset}
wget "${ANDROID_SDK}" -O "android-sdk.tgz"
 
echo -e ${ColYellowF}"Extract the archive."${ColReset}
tar zxf "android-sdk.tgz" -C "${INSTALL_PATH}"
 
echo -e ${ColYellowF}"Rename the folder to \"android-sdk\"."${ColReset}
cd "${INSTALL_PATH}" && mv "android-sdk-linux" "android-sdk"
 
echo -e ${ColYellowF}"Change ownership of the folder."${ColReset}
chown -R root:root "${INSTALL_PATH}/android-sdk"
 
echo -e ${ColYellowF}"Change permissions on folders and files."${ColReset}
chmod -R 755 *
 
# Install JDK and Apache Ant
echo -e ${ColYellowF}"Install JDK and Apache Ant."${ColReset}
apt-get -qq -y install default-jdk ant
 
echo -e ${ColYellowF}"Remove the archive."${ColReset}
cd /tmp
rm "android-sdk.tgz"
 
echo -e ${ColGreenF}"Android sdk extraction complete."${ColReset}
 
echo -e ${ColYellowF}"Update the sdk (This can take a long time)"${ColReset}
cd "${INSTALL_PATH}/android-sdk/tools"
./android update sdk --no-ui
 
echo -e ${ColGreenF}"Android sdk installation complete."${ColReset}
echo -e "=========================================="
echo -e "Now, add to your user's .bashrc file :"
echo -e "export ANDROID_HOME=${INSTALL_PATH}/android-sdk"
echo -e "export PATH=\$PATH:\$ANDROID_HOME/tools"
echo -e "export PATH=\$PATH:\$ANDROID_HOME/platform-tools"
echo -e "=========================================="
echo "Restart your session for installation to complete..."
```
**Note** : Penser à faire un snapshot de la vm ;)

## Installer ionic
[source](http://ionicframework.com/docs/guide/installation.html)

`sudo npm install -g cordova@6.2.0`

`sudo npm install -g ionic@1.4.3`

## Installer les packages android sdk nécéssaires
Oui c'est encore un truc long...

Ouvrir en tant que root : 

`/opt/android-sdk/tool/android`

cocher les options selon sa version d'android installée sur son device.

## Tester
### Configurer son appareil android
* Aller dans le menu "à propos" dans la configuration de votre appareil.
* Toucher 7 fois le champ de la version du kernel => les options de debug usb apparaissent.

(note : si il y a plusieurs comptes utilisateur sur l'appareil, utiliser le compte principal (le premier créé)).

* Connecter l'appareil à l'ordinateur par l'usb (si virtualbox, penser à lui dire qu'il active cet appareil dans le menu usb)
* lancer

`adb devices`

votre appareil doit y apparaitre (sinon c'est balo).
* lancer

`cordova run android`

ou

`ionic run android`

Si une ancienne version de l'application a été installée et que l'appareil répond : "INSTALL_FAILED_VERSION_DOWNGRADE" c'est que l'application est déjà installée mais qu'il ne peut pas la mettre à jour donc la désinstaller en utilisant le gestionnaire d'application (si l'appareil contient plusieurs utilisateurs, choisir de désinstaller pour tous les utilisateurs)

### Débugger avec chrome
Aller sur la page : 

`chrome://inspect`