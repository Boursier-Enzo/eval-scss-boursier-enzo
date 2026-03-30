# Multi-fichiers

## Pourquoi découper en plusieurs fichiers ?

Un projet réel avec des dizaines de composants ne peut pas tenir dans un seul fichier SCSS. Ce serait illisible.

SCSS permet de découper le code en plusieurs fichiers et de les relier. Jusqu'à récemment, ça se fais avec `@use` et `@forward`.


---

## Les fichiers partiels

Un fichier partiel est un fichier SCSS dont le nom commence par un underscore `_` :

```
_variables.scss
_mixins.scss
_boutons.scss
```

L'underscore indique à Sass que ce fichier ne doit pas être compilé seul en CSS — il est fait pour être importé par d'autres.

---

## `@use` — importer un fichier

`@use` charge un fichier SCSS et le rend accessible.

```
$couleur-primaire: #3498db;
$espacement-md: 16px;
```

```
@use 'variables';

.bouton {
  background: variables.$couleur-primaire;  
  padding: variables.$espacement-md;
}
```

---

## `@forward` — exposer un fichier vers l'extérieur

`@forward` sert à re-exporter le contenu d'un fichier. C'est utile pour créer un fichier "point d'entrée" qui regroupe plusieurs partiels.

```
@forward 'variables';
@forward 'mixins';
@forward 'fonctions';
```

```
@use '../abstracts' as a; 

.bouton {
  background: a.$couleur-primaire; 
  @include a.flex-center;         
}
```