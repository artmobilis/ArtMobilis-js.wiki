# Processus de dev

## Sommaire
  - [Git](#git)
    - [Description des dépôts](#description-des-d%C3%A9p%C3%B4ts)
    - [Forker les dépôts](#forker-les-d%C3%A9p%C3%B4ts)
    - [Faire valider ses modifications](#faire-valider-ses-modifications)
  - [Applications tierces](#applications-tierces)
    - [Electron](#electron)
    - [Cordova](#cordova)
    - [AngularJs](#angularjs)
    - [Ionic](#ionic)
    - [npm](#npm)
      - [Fonctionnement de npm](#fonctionnement-de-npm)
        - [Le fichier "package.json"](#le-fichier-packagejson)
    - [bower](#bower)
      - [Fonctionnement de bower](#fonctionnement-de-bower)
        - [Le fichier "bower.json"](#le-fichier-bowerjson)
        - [Le fichier ".bowerrc"](#le-fichier-bowerrc)
    - [gulp](#gulp)
      - [Fonctionnement de gulp](#fonctionnement-de-gulp)
        - [Le fichier "gulpfile.js"](#le-fichier-gulpfilejs)
      - [Description des tâches gulp par projet](#description-des-t%C3%A2ches-gulp-par-projet)
    - [jshint](#jshint)
  - [Mise en pratique](#mise-en-pratique)
    - [Artmobilib-js](#artmobilib-js)
    - [ArtMobilis-js-ngmodules](#artmobilis-js-ngmodules)
    - [ArtMobilis-js](#artmobilis-js)
    - [ArtMobilis-js-editor](#artmobilis-js-editor)

## Git

### Description des dépôts
  - [ArtMobilib-js](https://github.com/artmobilis/ArtMobilib-js) contient des librairies en javascript natif concernant la réalité augmentée.
  - [ArtMobilis-js-ngmodules](https://github.com/artmobilis/ArtMobilis-js-ngmodules) contient des modules angularjs communent à l'application finale et l'éditeur.
  - [ArtMobilis-js](https://github.com/artmobilis/ArtMobilis-js) est l'application finale destinée aux appareils mobiles. Cette appli utilise ionic (angularjs+cordova).
  - [ArtMobilis-js-editor](https://github.com/artmobilis/ArtMobilis-js-editor) est un éditeur de "parcours" destiné à être utilisé par l'application finale. Cet éditeur est une application desktop utilisant "electron".
  - [ArtMobilis-examples](https://github.com/artmobilis/ArtMobilis-examples) contient des fichiers d'exemple générés par l'éditeur.

### Forker les dépôts
  - Se connecter sur github.com avec son compte perso.
  - Aller sur le dépôt [ArtMobilib-js](https://github.com/artmobilis/ArtMobilib-js) puis appuyer sur le bouton "Fork" (en haut à droite).
  Cette action va créer une version perso du dépôt.
  - Faire pareil pour
    - [ArtMobilis-js-ngmodules](https://github.com/artmobilis/ArtMobilis-js-ngmodules),
    - [ArtMobilis-js](https://github.com/artmobilis/ArtMobilis-js),
    - [ArtMobilis-js-editor](https://github.com/artmobilis/ArtMobilis-js-editor)
    - [ArtMobilis-examples](https://github.com/artmobilis/ArtMobilis-examples)
  - Cloner nos dépôts personnels sur notre ordi en local avec `git clone git@github.com:mon_utilisateur/ArtMobilib-js.git` (sur chaque dépôt)
  - Dans chaque dépôt, ajouter le dépôt original en tant que "remote" avec `remote add original https://github.com/artmobilis/ArtMobilib-js.git` (sur chaque dépôt)
  - Faire un `git fetch original` (sur chaque dépôt)
  - Vérifier et synchroniser les mises à jour du dépot original avec `git merge original/master origin/master` (sur chaque dépôt)

### Faire valider ses modifications
Si on effectue une modification locale d'un des fichiers, utiliser `git add`, `git commit`, `git push` puis aller sur la page github de notre dépôt personnel pour cliquer sur le bouton "New pull request".

Suite à la demande de pull request, une autre personne de la "team" validera (ou pas) le pull request pour qu'il soit "mergé" au code original.

Voir la doc du ["workflow git"](https://github.com/artmobilis/ArtMobilis/wiki/fr-workflow-git).

## Applications tierces

Les outils externes utilisés sont (à ce jour) :
  - Electron
  - Cordova
  - AngularJs
  - Ionic
  - npm
  - bower
  - gulp
  - jshint

### Electron

http://electron.atom.io/

Electron est une application permettant de compiler une application javascript vers une application "desktop" pour "osx", "linux" et "windows".

Electron est utilisé seulement dans "ArtMobilis-js-editor" afin de générer l'application finale.

Nous n'allons pas décrire le fonctionnement de Electron dans ce document.

### Cordova

https://cordova.apache.org/

Cordova est une application permettant de compiler une application javascript vers du language machine pour "android", "ios" et "windows mobile".

Cordova est utilisé par Ionic seulement dans l'application "ArtMobilis-js" afin de générer l'application finale.

Nous n'allons pas décrire le fonctionnement de Cordova dans ce document.

### AngularJs

https://angularjs.org/

AngularJs est un framework javascript permettant d'écrire une application en respectant le format MVC (Modèle Vue Controller).

Son système de "data binding" permet d'avoir un lien direct entre le code javascript et la sortie html sans avoir à toucher au DOM.

AngularJs est seulement utilisé dans les applications "ArtMobilis-js" et "ArtMobilis-js-editor".

Nous n'allons pas décrire le fonctionnement de AngularJs dans ce document.

### Ionic

http://ionicframework.com/

Ionic est un framework javascript permettant de créer des applications "mobiles" en javascript.

Ionic utilise :

  - Cordova
  - AngularJs
  - NodeJs (dont npm)
  - bower
  - gulp

Ionic est seulement utilisé dans l' application "ArtMobilis-js".

Nous n'allons pas décrire le fonctionnement de Ionic dans ce document.

### npm
https://www.npmjs.com/

`npm` est le "gestionnaire de paquets" de nodejs. Celui ci nous permet de facilement installer les modules nécéssaires.

Les modules installés par npm ne sont pas utilisés par l'application finale et servent au développement.

On peut chercher un module en utilisant la commande `npm search nom_du_module` ou bien chercher sur le site : https://www.npmjs.com/

#### Fonctionnement de npm

On peut installer un module NodeJs en exécutant la commande suivante : `npm install nom_du_module_nodejs`

Cette action va créer le dossier "node_modules" à l'emplacement où on a lancée la commande. Ce dossier contient les modules qu'on lui a demandé d'installer.

On peut aussi installer un module "globalement", ce qui veut dire que tous les utilisateurs de la machine auront accès au module installé sans avoir besoin de l'installer au niveau application.

Pour installer un module au niveau "global", utiliser le compte administrateur de la machine puis ajouter le parametre "-g". Exemple : `npm install -g nom_du_module_nodejs`.

##### Le fichier "package.json"

Ce fichier contient la liste des modules NodeJs (dépendences) qu'on souhaite installer (il est écrit au format json).

Si ce fichier contient une liste de dépendences, on peut toutes les installer avec une seule commande : `npm install` (tout court).

Cette action installera bien sûr les dépendences dans le dossier "node_modules".

Si on souhaite ajouter une dépendence dans le fichier "package.json", on peut soit le faire à la main, soit utiliser le parametre "--save" à la commande `npm install nom_du_module_nodejs` ou utiliser "--save-dev" pour que le module soit installé en mode "dev". Exemple : `npm install --save-dev nom_du_module_nodejs`.

### bower
http://bower.io/

`bower` est un gestionnaire de paquets pour javascript. Bower est un module NodeJs.

Les librairies installées par bower seront visibles et utilisées par l'application finale côté client.

On peut chercher une librairie en utilisant la commande `bower search nom_de_la_librairie` ou bien chercher sur le site : http://bower.io/search/

Sachant que nous allons avoir besoin de bower dans chaque dépot, autant l'installer globalement sur la machine avec : `npm install -g bower`

#### Fonctionnement de bower

On peut installer une librairie javascript en exécutant la commande suivante : `bower install nom_de_la_librairie`

Cette action va créer le dossier "bower_components" à l'emplacement où on a lancée la commande. Ce dossier contient les librairies qu'on lui a demandé d'installer.

##### Le fichier "bower.json"

Ce fichier contient la liste des librairies (dépendences) qu'on souhaite installer (il est écrit au format json).

Si ce fichier contient une liste de dépendences, on peut toutes les installer avec une seule commande : `bower install` (tout court).

Cette action installera bien sûr les dépendences dans le dossier "bower_components".

Si on souhaite ajouter une dépendence dans le fichier "bower.json", on peut soit le faire à la main, soit utiliser le parametre "--save" à la commande `bower install nom_du_module_nodejs` ou utiliser "--save-dev" pour que le module soit installé en mode "dev". Exemple : `bower install --save-dev nom_de_la_librairie`.

##### Le fichier ".bowerrc"

Ce fichier contient les réglages de bower au niveau application.

Dans le dépôt ArtMobilis-js nous lui demandons deux choses :
  - Installer les librairies dans le dossier "www/lib" (sinon, il les aurait installées dans "bower_components")
  - Dans "ignoredDependencies", on lui demande de ne pas installer les librairies listées car elles sont déjà incluses dans Ionic sous forme de "bundle".

### gulp
http://gulpjs.com/

`gulp` est un utilitaire de gestion de tâches. Gulp est un module NodeJs.

Gulp permet de définir des "tâches" à effectuer afin d'automatiser certains processus (par exemple, on peut lui demander de copier tel fichier à tel endroit ou bien de vérifier le code javascript ou le minimiser etc...).

Sachant que nous allons avoir besoin de gulp dans chaque dépot, autant l'installer globalement sur la machine avec : `npm install -g gulp`

#### Fonctionnement de gulp

On définit des tâches à effectuer dans le fichier "gulpfile.js" puis on exécute cette tache en lançant soit la commande `gulp` tout court pour lancer les tâches définies par défaut, soit en donnant le nom de la tâche en paramètre.

##### Le fichier "gulpfile.js"

Ce fichier contient les tâches à effectuer. Les tâches peuvent être "chainées".

Il contient chaque tâche à qui on définit un nom puis une tache par défaut qui exécute les tâches listées.

Pour lancer les tâches par défaut, on lance `gulp` tout court.

Si le fichier gulpfile.js n'est pas dans le dossier courant (comme dans ArtMobilib-js) on ajoute le parametre `--gulpfile` suivi du chemin vers le fichier gulpfile.js. Exemple : `gulp --gulpfile utils/gulpfile.js`

Pour lancer une tâche spécifique, on met le nom de la tache en parametre. (par exemple : `gulp lint-artmobilib`)

#### Description des tâches gulp par projet
- ArtMobilib-js
  - lint (Vérifie le code javascript pour voir si il y a des erreurs de mise en forme et respect des standards)
  - minify-artmobilib (Concatène le contenu du dossier "src" puis génère un fichier "artmobilib.js" dans le dossier "build" puis minimifie le code dans le fichier "artmobilib.min.js" dans le dossier "build")
  - watch (écoute si il y a une modification dans le dossier "src" et si c'est le cas, il lance automatiquement la tâche "minimify-artmobilib")

- ArtMobilis-js-ngmodules
  - lint (Vérifie le code javascript pour voir si il y a des erreurs de mise en forme et respect des standards)

- ArtMobilis-js
  - sass (tâche générée par Ionic qui compile les scripts sass (du dossier /scss) vers css (dans le dossier /www/css))
  - lint-artmobilib (Vérifie le code javascript du dépôt local de ArtMobilib-js se trouvant dans le même dossier que ArtMobilis-js)
  - lint-ngmodules (Même chose pour le dépôt ArtMobilis-js-ngmodules)
  - minify-artmobilib (Concatène et minimifie le contenu du dossier "src" du dépôt local ArtMobilib-js puis le copie dans le dossier "build" du dépôt local ArtMobilib-js puis dans le dossier "/www/lib/ArtMobilib/build" du dépôt local ArtMobilis-js)
  - copy-ngmodules (Copie le contenu du dossier "modules" du dépôt local ArtMobilis-js-ngmodules vers le dossier "/www/lib/ArtMobilis-js-ngmodules/modules" du dépôt local ArtMobilis-js)
  - watch (écoute si il y a une modification du dossier "scss" et du dossier "src" du dépot local ArtMobilib-js et du dossier "modules" du dépôt local ArtMobilis-js-ngmodules et effectue automatiquement les actions nécéssaires si il y a eu une modification comme recompiler, copier, etc...)
  - install (tâche générée par Ionic qui installe les librairies nécéssaires par bower apres avoir vérifié l'existance de git)
  - git-check (Tâche générée par Ionic qui vérifie si git est installé sur la machine)

- ArtMobilis-js-editor
  - serve (Copie les fichiers des autres dépôts puis lance l'application Electron et écoute plusieurs choses.)
    - watch index.js (Si le fichier "index.js" est modifié, l'application est redémarée automatiquement)
    - watch app/**/* (Si un fichier du dossier app est modifié, la partie rendue de l'application est rechargée automatiquement)
    - watch artmobilib-s (Si un fichier du dossier "src" dépôt local ArtMobilib-js est modifié, la tâche "minimify-artmobilib" est exécutée et la partie rendue de l'application est rechargée automatiquement)
    - watch artmobilis_js_ngmodules (Si un fichier du dossier "modules" du dépôt local ArtMobilis-js-ngmodules est modifié, la tâche "copy-ngmodules" est exécutée et la partie rendue de l'application est rechargée automatiquement)
  - lint-artmobilib (Vérifie le code javascript du dépôt local de ArtMobilib-js se trouvant dans le même dossier que ArtMobilis-js)
  - lint-ngmodules (Même chose pour le dépôt ArtMobilis-js-ngmodules)
  - minify-artmobilib (Concatène et minimifie le contenu du dossier "src" du dépôt local ArtMobilib-js puis le copie dans le dossier "build" du dépôt local ArtMobilib-js puis dans le dossier "/app/lib/ArtMobilib/build" du dépôt local ArtMobilis-js-editor)
  - copy-ngmodules (Copie le contenu du dossier "modules" du dépôt local ArtMobilis-js-ngmodules vers le dossier "/app/lib/ArtMobilis-js-ngmodules/modules" du dépôt local ArtMobilis-js-editor)
  - watch (écoute si il y a une modif dans artmobilib-js ou artmobilis-js-ngmodules et lance les tâches de copie automatiquement si il y a eu modif)

### JsHint
http://jshint.com/

`jshint` est un outil permettant de détecter les problèmes éventuels dans le code javascript et définir des conventions d'écriture.

Par exemple, il peut vérifier si le code respecte bien l'indentation et si il y a des erreurs de nommage de variable ou oubli de parentheses.

Dans notre cas, jshint est utilisé dans les tâches gulp avant les opérations de copie.

On peut définir des réglages en plaçant un fichier .jshintrc à la racine de notre projet. Les options du fichiers .jshintrc sont décrites sur cette page : http://jshint.com/docs/options/

Exemple de fichier .jshintrc pris dans le dépot de jshint :

```
{
  "boss":      true,
  "node":      true,
  "eqeqeq":    true,
  "strict":    true,
  "newcap":    false,
  "undef":     true,
  "unused":    true,
  "onecase":   true,
  "lastsemic": true
}
```

## Mise en pratique

Apres avoir cloné tous les dépôts dans le même dossier, nous nous retrouvons avec les dossiers :
  - ArtMobilib-js
  - ArtMobilis-js
  - Artmobilis-js-editor
  - ArtMobilis-js-ngmodules

### Artmobilib-js

Application écrite en javascript natif.

Dossiers apres le clônage git :

- build (Contient la librairie une fois concaténée `artmobilib.js` et minimisée `artmobilib.min.js`)
- doc (Contient la référence du code. Ce dossier est généré par le script "gen_doc.ps1" qui est dans le dossier "utils")
- src (Contient le code source de ArtMobilib-js. C'est ce code qui sera "compilé" dans le dossier "build")
- utils (Contient des scripts utiles à la compilation)

Normalement on a besoin de ne rien installer dans ce dépôt local mais si on souhaite seulement travailler sur ArtMobilib-js, on se rend dans ce dossier et on peut installer (si on le souhaite) les modules gulp avec la commande :

`npm install`

et/ou les librairies javascript externes (qui apparaitront dans un sous dossier lib) avec la commande :

`bower install`

ensuite, on peut lancer (et laisser tourner) en ligne de commande :

`gulp --gulpfile utils/gulpfile.js watch`

qui écoutera toute modification de code puis le vérifiera puis reconcatenera et minifiera (et la chevillette cherra).

Le dossier "node_modules" a été créé apres avoir lancé `npm install` (qui est ignoré par git dans le .gitignore).

Le dossier "lib" a été créé apres avoir lancé `bower install` (qui est ignoré par git dans le .gitignore).

Le script "build.ps1" se trouvant dans le dossier "utils" est un script "powershell" qui concatene et minifie le code (equivalent de la commande `gulp --gulpfile utils/gulpfile.js minify-artmobilib` ).

Le script "gen_doc.ps1" se trouvant dans le dossier "utils" est un script "powershell" qui génère les fichiers de doc se trouvant dans le dossier "doc".

### ArtMobilis-js-ngmodules

Modules écrits en AngularJS qui sont communs à ArtMobilis-js et ArtMobilis-js-editor.

Dossiers apres le clônage git :

- doc (Contient la référence du code. Ce dossier est généré par un script externe)
- modules (Contient les modules AngularJs qui sont communs aux différentes applications ArtMobilis)
- utils (Contient des scripts utiles)

Normalement on a besoin de rien installer dans ce dépôt local mais si on souhaite seulement travaillre sur ArtMobilis-js-ngmodules, on se rend dans ce dossier et on peut installer (si on le souhaite) les modules gulp avec la commande :

`npm install`

Il y a une seule tâche gulp de définie (hint) qui vérifie le code source :

`gulp --gulpfile utils/gulpfile.js lint`

Le dossier "node_modules" a été créé apres avoir lancé `npm install` (qui est ignoré par git dans le .gitignore).

### ArtMobilis-js

Application écrite avec Ionic et destinée à être exécuter sur une plateforme mobile.

Dossiers apres le clônage git :

- hooks (Contient des scripts nécéssaires à la compilation du code avec Cordova)
  - after_prepare (Contient des scripts qui sont lancés juste avant la compilation du code avec Cordova)
- resources (Ce dossier est géré par Cordova et contient des elements necessaires à la compilation)
- scss (Contient des scripts au format scss étant ensuite compilés en css (dans www/css) lors de la compilation avec Cordova ou lors d'un lancement de `ionic serve`)
- www (Contient l'application finale)
  - assets (Contient les fichiers décrivant le parcours utilisé par l'application finale.)
  - css (Contient les fichiers css)
  - img (Contient des images nécéssaires à l'application)
  - js (Contient l'application principale écrite avec AngularJs)
  - lib (Contient les librairies externes nécéssaires à l'application principale (ne rien modifier dans ce dossier))
  - templates (Contient des fichiers templates en html utilisés par l'application du dossier "js")

Pour travailler sur ArtMobilis-js, il faut d'abord :

installer les modules NodeJs nécéssaires avec :

`npm install`

installer les librairies javascript nécéssaires avec :

`bower install`

Bower ira chercher les librairies sur le net et les mettra dans /www/lib.

Voici la liste des librairies que bower installera (à ce jour) :

  - js-aruco (version actuelle qui n'a pas bougé depuis plusieurs mois)
  - jsfeat (version 0.0.8)
  - libgif-js (version du commit #8c044e1 car il y a eu des modifs depuis qui ne sont pas compatibles avec le code de ArtMobilib-js actuel)
  - three.js (version "r73" car il y a eu des modifs depuis qui ne sont pas compatibles avec le code de ArtMobilib-js actuel)
  - ArtMobilib (le dossier "build" du dépôt github est récupéré et copié dans /www/lib)
  - ArtMobilis-js-ngmodules (le dossier "modules" du dépôt github est récupéré et copié dans /www/lib)

Une fois "npm install" et "bower install" utilisés, il est possible de travailler sur le code (dans le dossier /www/js).

Si on souhaite faire des modifs sur ArtMobilib-js ou ArtMobilis-js-ngmodules, **on fait les modifs dans leurs dépôts locaux non pas dans ArtMobilis-js**.

Le mieux est d'utiliser la commande `ionic serve` et la laisser tourner pendant qu'on fait les modifs.

Si il y a une modification dans le dépôt local de ArtMobilib-js ou ArtMobilis-js-ngmodules, les taches de minification et copie sera faite automatiquement vers ArtMobilis-js.

Sans utiliser `ionic serve` il est possible de lancer indépendemment les tâches gulp de verification et/ou copie directement (voir plus haut les infos sur gulp).

Si on souhaite compiler ou lancer l'appli sur mobile, vérifier que notre device soit bien connecté puis :
- ajouter la plateforme nécéssair comme `ionic platform add android`
- lancer l'application sur la plateforme avec `ionic run android`

### ArtMobilis-js-editor

Application écrite en AngularJs puis compilée avec "Electron" qui génère une application "desktop" utilisable sous linux, windows et osx.

Dossiers apres le clônage git :

- app (Contient l'application finale)
  - assets (Contient les fichiers décrivant le parcours utilisé par l'application finale.)
  - css (Contient les fichiers css)
  - fonts (Contient des polices de caractere)
  - js (Contient l'application principale écrite avec AngularJs)
  - lib (Contient les librairies externes nécéssaires à l'application principale (ne rien modifier dans ce dossier))
  - templates (Contient des fichiers templates en html utilisés par l'application du dossier "js")

Pour travailler sur ArtMobilis-js-editor, il faut d'abord :

installer les modules NodeJs nécéssaires avec :

`npm install`

installer les librairies javascript nécéssaires avec :

`bower install`

Bower ira chercher les librairies sur le net et les mettra dans /app/lib.

Voici la liste des librairies que bower installera (à ce jour) :

  - angular (angularjs)
  - angular-mocks
  - angular-route
  - angular-ui-router
  - angular-bootstrap
  - angular-animate
  - angular-uuid4
  - js-aruco (version actuelle qui n'a pas bougé depuis plusieurs mois)
  - jsfeat (version 0.0.8)
  - libgif-js (version du commit #8c044e1 car il y a eu des modifs depuis qui ne sont pas compatibles avec le code de ArtMobilib-js actuel)
  - three.js (version "r73" car il y a eu des modifs depuis qui ne sont pas compatibles avec le code de ArtMobilib-js actuel)
  - ArtMobilib (le dossier "build" du dépôt github est récupéré et copié dans /app/lib)
  - ArtMobilis-js-ngmodules (le dossier "modules" du dépôt github est récupéré et copié dans /app/lib)

Une fois "npm install" et "bower install" utilisés, il est possible de travailler sur le code (dans le dossier /app/js).

Si on souhaite faire des modifs sur ArtMobilib-js ou ArtMobilis-js-ngmodules, **on fait les modifs dans leurs dépôts locaux non pas dans ArtMobilis-js-editor**.

Le mieux est d'utiliser la commande `gulp serve` et la laisser tourner pendant qu'on fait les modifs.

Si il y a une modification dans le dépôt local de ArtMobilib-js ou ArtMobilis-js-ngmodules, les taches de minification et copie seront lancées automatiquement vers ArtMobilis-js-editor.

Sans utiliser `gulp serve` il est possible de lancer indépendemment les tâches gulp de verification et/ou copie directement (voir plus haut les infos sur gulp).