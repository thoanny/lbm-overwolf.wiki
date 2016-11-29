GruntJS est utile pour deux cas : 
* pour combiner et optimiser le poids des fichiers JS et CSS ;
* pour générer les fichiers du plugin, utiles à Overwolf.

## Installer GruntJS

Placez vous à la racine du dossier du plugin (au niveau du fichier `package.json`), ouvrez une fenêtre de commande, puis tapez `npm install`. Pour plus de détails, rendez-vous sur [GruntJS > Getting started](http://gruntjs.com/getting-started).

## Combiner et optimiser

### `grunt`
Identique à `grunt watch`.

### `grunt sass`
Génère le fichier CSS `Files/css/style.css` à partir du fichier SASS `Files/sass/style.scss`.

### `grunt cssmin`
Combine et réduit le poids de plusieurs fichiers CSS vers le fichier `Files/css/style.min.css`.

### `grunt css`
Lance les tâches dans l'ordre suivant : `grunt sass` puis `grunt cssmin`.

### `grunt uglify`
Combine et réduit le poids de plusieurs fichiers JS vers le fichier `Files/js/main.min.js`.

## Générer les fichiers u plugin

### `grunt prepare`
Lance les tâches dans l'ordre suivant : `grunt uglify`,  `grunt sass`, `grunt cssmin`.

### `grunt overwolf`
Lance les tâches dans l'ordre suivant : `grunt copy` puis  `grunt htmlmin`.

Cette commande doit être exécutée après `grunt prepare`.

`grunt copy` copie une liste de fichiers définis vers le répertoire `dist/`.

`grunt htmlmin` réduit le poids des fichiers HTML avant de les déplacer vers le répertoire `dist/`.