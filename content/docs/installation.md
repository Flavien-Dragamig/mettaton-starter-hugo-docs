---
title: Installation
weight: 20
bookToc: true
---

# Installation

## Prérequis

- [Hugo **extended**](https://gohugo.io/installation/) `v0.145` ou supérieur
- Git

Vérifiez votre version :

```bash
hugo version
```

La mention `extended` est requise par certains thèmes pour la compilation SCSS.

## Récupérer le dépôt

```bash
git clone https://github.com/Flavien-Dragamig/mettaton-starter-hugo-docs.git
cd mettaton-starter-hugo-docs
```

Aucune commande `git submodule update` n'est nécessaire : le thème est déjà
présent dans `themes/hugo-book/`.

## Lancer le serveur de développement

```bash
hugo server -D
```

Le site est servi sur [http://localhost:1313](http://localhost:1313) avec
rechargement à chaud.

## Générer le site de production

```bash
hugo --gc --minify
```

Le rendu statique est écrit dans le dossier `public/`, prêt à être déployé sur
n'importe quel hébergeur statique (GitHub Pages, Netlify, Vercel, S3…).
