# Mettaton Starter — Hugo Docs

Starter de **documentation statique** basé sur [Hugo](https://gohugo.io/) et le
thème [hugo-book](https://github.com/alex-shpak/hugo-book).

Dépôt **100 % autonome** : le thème est vendoré dans `themes/hugo-book/` (aucun
submodule Git). Un simple `git clone` suffit pour builder.

## Prérequis

- Hugo **extended** `v0.145+`
- Git

## Lancer en local

```bash
hugo server -D
```

Site disponible sur http://localhost:1313.

## Builder pour la production

```bash
hugo --gc --minify
```

Sortie statique dans `public/`.

## Structure

```
content/        pages Markdown (accueil + section docs/)
themes/hugo-book/  thème vendoré
hugo.toml       configuration
```
