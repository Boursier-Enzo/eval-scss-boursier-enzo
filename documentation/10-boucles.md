# Boucles

Les boucles permettent de générer du CSS répétitif automatiquement.

---

## `@for` — boucle numérique

`@for` répète un bloc un certain nombre de fois, avec un compteur.

### Syntaxe

```
@for $i from 1 through 5 {
}

@for $i from 1 to 5 {
  
}
```

## `@each` — boucle sur une collection

`@each` parcourt une liste ou une map. C'est souvent la boucle la plus utile du quotidien.

### Syntaxe

```
$couleurs: rouge, bleu, vert;

@each $couleur in $couleurs {
  .texte-#{$couleur} {
    color: $couleur;
  }
}
```

---

## `@while` — boucle conditionnelle

`@while` répète tant qu'une condition est vraie. C'est la boucle la moins courante en SCSS — `@for` et `@each` couvrent la grande majorité des besoins.

### Syntaxe

```
$i: 1;

@while $i <= 5 {
  .element-#{$i} {
    z-index: $i * 10;
  }
  $i: $i + 1; 
}
```
