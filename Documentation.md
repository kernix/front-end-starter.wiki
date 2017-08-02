# Documentation du Starter Front-End
## Présentation
Le Starter Front-End est un outil qui permet rapidement d'installer un process de développement front-end sur n'importe quel type de projet ou de commencer un projet d'intégration sous php.
**Le starter a pour socle le framework [Bootstrap](http://getbootstrap.com/).**

## Prérequis
* [Homebrew](https://brew.sh/index_fr.html) (>=6.9.1)
> Il est recommandé d'utiliser pour installer et gérer les packages pour macOS.
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
* [Node.js](https://nodejs.org/en/) (>=6.9.1)
> brew install node
* [Gulp](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md) (3.9.x)
> npm install gulp -g
* [Less](http://lesscss.org)(v2.7.2)
> npm install less -g
* [Yarn](https://yarnpkg.com/en/docs/install) (>=0.27.5)
> brew install yarn

## Technologies et frameworks utilisés:
- [Bootstrap](http://getbootstrap.com/) (v3.3.7)
- [Jquery](http://getbootstrap.com/) (v3.2.1)

## Arborescence 
```
dist/
├── css/
├── js/
├── vendor/
├── ...
docs/
src/
├── fonts/
├── gulp/
├── img/
├── less/
│   ├── ...
│   ├── main.less
└── js/
    ├── main.js
    gulpfile.js
    package-lock.json
    package.json
    yarn.lock
README.md
```
* **dist**: dossier regroupant le CSS et JS (compilé et minifié) et les vendors.
* **docs**: dossier de documentation sur les principaux composants du starter (Bouton, input,...) 
* **src**: dossier regroupant l'ensemble des fonctionnalités pour de développement front-end (fonts, js, less, gulp-webpack, gulp, etc)

## Installation
### Readme 
Voir le README pour voir rapidement comment lancer le starter (https://github.com/jbphamkernix/Front-End-Framework/blob/develop/README.md)

### SRC

## Syntaxe CSS
* `<nom>-wrap ex: home-wrap`
* `<nom>-section ex: search-section`
* `<nom>-block`
* `<nom>-title`
* `<nom>-text`
* `<nom>-link `

## JS

## Gulp
### Icon Font & Lib Icon Font
### Typo Font
### Img
### Favicon 
### Copy des vendors



