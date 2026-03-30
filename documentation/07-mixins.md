# Mixins

## Certains blocs de CSS reviennent constamment : centrer un élément, ajouter un media query etc..

Sans mixin, on copie-colle.

Un mixin est un bloc de styles réutilisable qu'on déclare une fois et qu'on appelle n'importe où avec `@include`.

---

## Créer et utiliser un mixin

```
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}


.hero {
  @include flex-center;
  height: 100vh;
}
```

---

## Où mettre les mixins ?

Dans `_mixins.scss` et on l'importe dans les autres fichiers.

---

## Mixins avec paramètres

On peut passer des valeurs au mixin, comme des arguments à une fonction et aussi leurs mettres une valeur de base :

```
@mixin shadow($x: 0, $y: 4px, $flou: 12px, $color: rgba(0,0,0,0.1)) {
  box-shadow: $x $y $flou $color;
}

.card {
  @include shadow;
}

.modal {
  @include shadow(0, 8px, 24px, rgba(0,0,0,0.2)); 
}
```
