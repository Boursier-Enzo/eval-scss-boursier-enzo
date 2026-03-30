# Syntaxe

## En SCSS la syntaxe ressemble a celle du HTML:

```
.nav {
  display: flex;

  ul {
    list-style: none;

    li {
      padding: 8px;

      a {
        color: white;

        &:hover {
          color: grey;
        }
      }
    }
  }
}
```

---

## Avec BEM et l'utilisation du &:

En SCSS le & permet de faire référence au sélécteur parent

```
.card {
  padding: 16px;
  border-radius: 8px;

  &__image {
    width: 100%;
  }

  &__title {
    font-size: 20px;
    font-weight: bold;
  }

  &--featured {
    border: 2px solid gold;
  }

  &--dark {
    background: #1a1a1a;
    color: white;
  }
}
```

---

## hériter de styles

`@extend` permet à un sélecteur de récupérer tous les styles d'un autre.

```scss
.card {
  padding: 12px 16px;
  border-radius: 4px;
}

.card--error {
  @extend .card;
  background-color: #d4edda;
  color: #155724;
}
