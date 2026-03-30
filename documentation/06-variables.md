# Variables

---

## Elle permet de stocker une valeur au lieu de la réécrire plusieurs fois

```
$color-1: #3498db;

.bouton {
  background: $color-1;
}

.card {
  color: $color-1;
}
```

---

## Où mettre les variables ?

Dans `_variables.scss` et on l'importe dans les autres fichiers.

Si tu déclares une variable dans un bloc, elle n'est accessible que dans ce bloc (**portée locale**) :

```scss
.card {
  $couleur-2: #ffffff; 

  background: $couleur-2;
}

.autre {
  background: $couleur-2;
}
```

---

## Variables SCSS vs variables CSS

Le CSS supporte aussi des variables :

```css
:root {
  --couleur-3: #111111;
}

.bouton {
  background: var(--couleur-3);
}
```

Les deux ont des usages différents :

| | Variables SCSS `$` | Variables CSS `--` |
|---|---|---|
| Disponibilité | À la compilation uniquement | À l'exécution dans le navigateur |
| Modifiable en JS | Non | Oui |
| Utilisable dans les mixins | Oui | Limité |
