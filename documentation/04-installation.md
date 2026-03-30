# Installation

## Prérequis - NPM

- Pour installer SASS il faut avoir NPM, pour vérifier si NPM est installer il faut taper : 
```
npm -v
```


## Installer Sass

```
npm install --save-dev sass
```

- Sass est installé dans le dossier `node_modules/`

Après installation, ton `package.json` contiendra SASS d'installer :

```
{
  "devDependencies": {
    "sass": "^1.70.0"
  }
}
```

---

## Compiler le SCSS

### Compilation manuelle

```
npx sass src/styles/main.scss dist/styles/main.css
```

Ça compile `main.scss` et génère `main.css`.

### Mode watch 

```
npx sass --watch src/styles/main.scss dist/styles/main.css
```

Sass surveille le fichier. Dès que tu sauvegardes, il recompile. Tu n'as rien à faire.

---

## Ajouter des scripts NPM

Dans `package.json`, ajoute des scripts pour ne pas retaper la commande à chaque fois :

```
{
  "scripts": {
    "sass": "sass --watch src/styles:dist/styles",
    "sass:build": "sass src/styles:dist/styles"
  }
}
```

Ensuite tu peux lancer :

```bash
npm run sass        
npm run sass:build 
```

---
