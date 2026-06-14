---
title: Introduction
weight: 10
bookToc: true
---

# Introduction

Le **Mettaton Starter — Hugo Docs** est un point de départ minimal mais complet
pour publier un site de documentation statique avec Hugo.

## Pourquoi ce starter

- **Autonome** : le thème `hugo-book` est vendoré dans `themes/`, sans submodule
  Git. Un simple `git clone` suffit pour builder.
- **Léger** : pas de dépendance Node ni de pipeline d'assets complexe.
- **Prêt pour la doc** : navigation latérale, table des matières, recherche
  intégrée (fuse.js).

## Structure du dépôt

```
.
├── content/
│   ├── _index.md          # page d'accueil
│   └── docs/              # section documentation
│       ├── _index.md
│       ├── introduction.md
│       ├── installation.md
│       └── configuration.md
├── themes/hugo-book/      # thème vendoré (sans .git)
├── hugo.toml              # configuration du site
└── README.md
```

## Étape suivante

Rendez-vous sur la page [Installation]({{< relref "installation" >}}) pour
lancer le site en local.
