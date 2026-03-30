# List & Map

SCSS propose deux types de collections pour stocker plusieurs valeurs dans une seule variable : les listes et les maps.

---

## Les listes 

Une liste, c'est une suite de valeurs séparées par des virgules.

```
$tailles: 8px, 16px, 24px, 32px;
$polices: 'Inter', 'Roboto', sans-serif;
```

### Accéder aux éléments

Les index commencent à 1 en SCSS :

```
$tailles: 8px, 16px, 24px, 32px;

$premiere: nth($tailles, 1); 
$longueur: length($tailles); 
```

### Usage concret

Les listes sont surtout utiles combinées avec `@each` pour générer des classes automatiquement :

```
$espacements: 4px, 8px, 16px, 24px, 32px;

@each $valeur in $espacements {
  .m-#{$valeur} {
    margin: $valeur;
  }
}
```

---

## Les maps 

Une map, c'est un ensemble de paires clé et valeur, comme un dictionnaire. Très pratique pour regrouper des valeurs liées.

```
$couleurs: (
  'primaire': #3498db,
  'secondaire': #2ecc71,
  'danger': #e74c3c,
  'avertissement': #f39c12,
);
```

### Accéder à une valeur

```
$c: map-get($couleurs, 'primaire');  
$d: map-get($couleurs, 'danger');    
```
