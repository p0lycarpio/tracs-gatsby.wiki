Lié à l'élément du backlog [10](https://github.com/p0lycarpio/tracs-gatsby/issues/10)

Découverte de Gatsby.js, grâce au [tutoriel](https://www.gatsbyjs.com/docs/tutorial/) disponible sur la [documentation officielle](https://www.gatsbyjs.com/docs/).

Compétences acquises :

* Configuration de l'environnement de développement et initialisation d'un projet
* Ajout de plugins, configuration du site
* Création de composant
* Chargement dynamique d'images

## Démarrer un projet

**Prérequis:** Node v14.15 ou plus

Initialisation d'un projet vide avec `gatsby new` (cli) ou `npm init gatsby`

## Configuration du site

Le fichier de configuration `gatsby-config.js` est généré automatiquement à l'étape précédente.
Il prend en compte :

* les métadonnées du site
* les plugins
* des [options diverses](https://www.gatsbyjs.com/docs/reference/config-files/gatsby-config/)

Les plugins sont à installer avec NPM et à ajouter à `gatsby-config.js` pour tout nouveau site.

```
npm install gatsby-source-filesystem
```

Les plugins comme `gatsby-source-filesystem` doivent être ajoutés au fichier de configuration et peuvent prendre des options.

Exemple d'un fichier de configuration :

```js
module.exports = {
  siteMetadata: {
    title: `Gatsby`,
  },
  plugins: [
    {
      resolve: `gatsby-source-filesystem`,
      options: {
        name: `pages`,
        path: `${__dirname}/src/pages/`,
      },
    },
    `gatsby-plugin-image`,
    `gatsby-plugin-sharp`

  ],
}
```

## Composants

Les composants sont issus de React. Gatsby fournit plusieurs types de composants :

* pages
* templates
* composant React

Voir [How does Gatsby use React Components?](https://www.gatsbyjs.com/docs/conceptual/building-with-components/#how-does-gatsby-use-react-components)

## Pages

Par défaut, toutes les fichiers Js du dossier `src/pages` constitue le site web. Ce sont donc des composants de pages.

Pour des articles, ou un blog, les pages vont ensuite générées à partir d'un template. On peut utiliser la notation des requêtes dans les noms de dossier et de fichiers comme `{mdx.frontmatter__type}/{mdx.slug}.js`. Voir en action dans [Fontionnalités#Plusieurs sources MDX](Fontionnalités#Plusieurs sources MDX) .

Cette solution fonctionnelle peut demander des efforts ensuite pour la maintenabilité.

`gatsby-node.js` permet de gérer la création des pages. 

Voir https://www.gatsbyjs.com/docs/programmatically-create-pages-from-data/
