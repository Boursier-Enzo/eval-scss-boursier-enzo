# L'architecture 7-1

## Le problème à résoudre

Une fois qu'on a des dizaines de fichiers SCSS, il faut une convention pour les organiser. Sans ça, chaque développeur fais comme il veut et ça deviens vite compliqué et peu pratique a maintenir.

---

## La structure complète

```
styles/
│
├── abstracts/
│   ├── _variables.scss
│   ├── _mixins.scss
│   ├── _fonctions.scss
│   └── _index.scss
│
├── base/
│   ├── _reset.scss
│
├── components/        
│   ├── _boutons.scss
│   ├── _cards.scss
│
├── layout/           
│   ├── _header.
│   ├── _footer.scss
│
├── pages/
│   ├── _accueil.scss
│   ├── _contact.scss
│   └── _index.scss
│
```
