# Qu'est-ce que Gatsby ?

Gatsby est un framework Javascript qui utilise les technologies React et GraphQL pour fonctionner. Il permet de construire un site statique généré à partir de sources de données différentes comme :

- API Rest

- des fichiers depuis le système (texte, Markdown...)

- bases de données (Postgres, Mongo...)

- des sites existants (WordPress, Drupal, Shopify...)

Le [GraphQL](https://graphql.org/), technologie très flexible sert à requêter ces différentes sources. Les données resultantes de ces requêtes peuvent ensuite être utilisées pour remplir des composants React et des pages. L'utilisation de `layout` permet de créer automatiquement un grand nombre de page à partir de données source. Voici un récapitulatif :

![](https://www.gatsbyjs.com/static/e45422900475b86807bc002fb6863b85/10d53/data-layer.png)

# Découverte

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

Tous les types de composants utilisent le JSX et donc par conséquent le React. Voir [How does Gatsby use React Components?](https://www.gatsbyjs.com/docs/conceptual/building-with-components/#how-does-gatsby-use-react-components)

## Pages

Par défaut, toutes les fichiers Js du dossier `src/pages` constitue le site web. Ce sont donc des composants de pages. Il est possible d'écrire le contenu directement en dur dans chaque fichier, ou requêter des données.

### Articles

Dans le cas vu dans le tutoriel, on utilise comme source de données le `filesystem` pour afficher des articles. Les fichiers sont donc stockés dans le dossier `src`. Ce sont des documents Markdown au format [MDX](https://mdxjs.com/) (adapté au React).

Pour des articles, ou un blog, les pages vont ensuite générées à partir d'un template. On peut utiliser la notation des requêtes dans les noms de dossier et de fichiers comme `{mdx.frontmatter__type}/{mdx.slug}.js`. Voir en action dans [Fontionnalités#Plusieurs sources MDX](Fonctionnalités#plusieurs-sources-mdx) .

Cette solution fonctionnelle peut demander des efforts ensuite pour la maintenabilité.

`gatsby-node.js` permet de gérer la création des pages. 

Voir https://www.gatsbyjs.com/docs/programmatically-create-pages-from-data/
