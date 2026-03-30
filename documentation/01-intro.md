# Informations

---

En CSS classique, tu vas vite te retrouver avec :
- La même couleur `#3498db` écrite 200 fois dans le projet
- Du code copié-collé parce qu'il n'y a pas de moyen de réutiliser des blocs
- Un fichier de 3000 lignes où il est dificile de s'y reperer
- Impossible de changer une valeur globalement

Le CSS est un langage de mise en forme, pas un langage de programmation. Il n'a pas de fonctions, pas de boucles. Ça devient compliqué des qu'un projet prend de l'ampleur.

---

SCSS est une extension du CSS qui ajoute des fonctionnalités de programmation : variables, fonctions, boucles, conditions, mixins.

la syntaxe SCSS est compatible avec le CSS. Tout CSS est aussi du SCSS. Tu peux donc apprendre sans te sentir submerger parcequ'il y a trop de choses a apprendre d'un coup.

---

| # | CSS | SCSS |
|---|---|---|
| Couleur réutilisable | Répéter `#3498db` partout | `$couleur-primaire: #3498db;` |
| Bloc de styles réutilisable | Copier-coller | Mixin |
| Styles imbriqués | Écrire des sélecteurs longs | Imbriquer directement |
| Logique conditionnelle | Impossible | `@if`, `@else` |
| Boucles | Impossible | `@for`, `@each` |
| Découper en plusieurs fichiers | `@import` | `@use`, `@forward` |

---

Le navigateur ne comprend que le CSS.

Le SCSS doit être compilé en CSS avant d'être envoyé au navigateur. C'est le rôle du préprocesseur.
