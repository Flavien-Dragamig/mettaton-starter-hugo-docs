---
title: Configuration
weight: 30
bookToc: true
---

# Configuration

Toute la configuration du site vit dans `hugo.toml`.

## Paramètres principaux

| Clé | Rôle |
|---|---|
| `baseURL` | URL de production du site |
| `title` | Titre affiché dans l'en-tête |
| `theme` | Nom du thème vendoré (`hugo-book`) |

## Paramètres du thème (`[params]`)

| Paramètre | Valeur par défaut | Description |
|---|---|---|
| `BookTheme` | `light` | Palette : `light`, `dark` ou `auto` |
| `BookToC` | `true` | Table des matières à droite des pages |
| `BookSection` | `docs` | Section racine rendue dans le menu |
| `BookSearch` | `true` | Recherche client (fuse.js) |
| `BookComments` | `false` | Bloc commentaires Disqus |

## Ajouter une page

Créez un fichier Markdown sous `content/docs/` avec un front matter :

```markdown
---
title: Ma nouvelle page
weight: 40
---

# Ma nouvelle page

Contenu…
```

Le champ `weight` contrôle l'ordre d'apparition dans le menu latéral.

## Menu et liens externes

Les entrées de menu globales se définissent dans les blocs `[[menu.before]]`
et `[[menu.after]]` de `hugo.toml`. Utilisez `pageRef` pour pointer vers une
page interne, ou `url` pour un lien externe.
