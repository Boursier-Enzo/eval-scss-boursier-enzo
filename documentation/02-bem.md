# BEM

En CSS, on nomme les classes comme on veut. C'est une liberté qui peut vite devenir un problème.

```css
.button { color: red; }
.text { font-size: 24px; }
```

Les conflits de noms arrivent, les styles s'écrasent entre eux, et personne ne sait si une classe sert encore à quelque chose.

---

BEM est une convention de nommage qui résout ça.

## C'est quoi BEM ?

BEM veut dire Block, Element, Modifier.

Chaque classe CSS décrit clairement à quoi elle appartient et ce qu'elle fait.


```html
<div class="card">
  <img class="card__image" />
  <h2 class="card__title">Mon titre</h2>
  <p class="card__description--disabled">Du texte</p>
</div>
```
---
Ici on peut observer:

- Block card

- Element image du Block card

- Modifier disabled de l'Element description du Block card
