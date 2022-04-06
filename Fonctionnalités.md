# Articles générés dynamiquement

*[US1: Lire des articles](https://github.com/p0lycarpio/tracs-gatsby/issues/1)*

L'approche de développement programatique permet de signifier à Gatsby que l'on souhaite générer une page par article selon le fichier `{mdx.slug}.js` qui lui même est dynamique. Pour la création du fichier en lui même, il respecte ce qu'il se trouve entre les acollades.

# Plusieurs sources MDX

*[US3: Consulter les articles d'un thème](https://github.com/p0lycarpio/tracs-gatsby/issues/9)*

Depuis une source unique de MDX, il est possible d'utiliser la notation `{mdx.slug}.js`. Cependant, lorsque j'ai voulu implémenter un autre type de page générées dynamiquement, les thèmes, Gatsby tombait en erreur lors du build :

```bash
6:15:10 PM: failed Building static HTML for pages - 5.023s
6:15:10 PM: error Building static HTML failed for path "/themes/gilberto-gil/"
```

Cela s'explique car j'ai réutilisé la même logique que pour le développement de la fonctionnalité [Articles générés dynamiquement](#Articles générés dynamiquement). Gatsby génère tout par défaut et essaye de générer un article dans le dossier thèmes.

```
|-- src
  |-- content
     |-- articles
        |-- post-1.mdx
     |-- themes
        |-- project-1.mdx
  |-- pages
```

## Solution

Pour palier ce problème, après de nombreuses recherches, j'ai trouvé un article de blog expliquant comment gérer ce cas de plusieurs sources MDX :

[Gatsby File System Route API: Multiple Source MDX](https://paulie.dev/posts/2021/03/file-system-routes-multi-source-mdx/)

# L'internationalisation

Pouvoir lire du contenu dans plusieurs langues.

*[US5: Lire un article dans une autre langue](https://github.com/p0lycarpio/tracs-gatsby/issues/8)*

Utilisation du fichier `gatsby-node.js` pour mieux gérer les pages. https://www.gatsbyjs.com/docs/creating-and-modifying-pages/

Après une étude des solutions d'i18n, j'ai trouvé que les plugins officiels [gatsby-theme-i18n](https://www.gatsbyjs.com/plugins/gatsby-theme-i18n/i18n) et [gatsby-theme-i18n-react-i18next](https://www.gatsbyjs.com/plugins/gatsby-theme-i18n-react-i18next/) permettent de répondre au besoin et fournissent des composats utiles comme *LocalizedLink* et *MdxLink*. Gastby fournit également un exemple plus bas niveau d'internationnalisation.

*[US7: Chosir la langue d'un article seulement](https://github.com/p0lycarpio/tracs-gatsby/issues/12)* : implémenter le changement de langue sur un article n'étant pas traduit. Gérer le cas du *fold-back*. Dans le template d'article, je fais une requête par `slug` et par `locale` ; si l'article n'existe pas, je recherche juste par `slug` et propose les autres articles disponibles.
