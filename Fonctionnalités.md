# Articles générés dynamiquement

## *[US1: Lire un article](https://github.com/p0lycarpio/tracs-gatsby/issues/1)*

J'ai des articles ; des fichiers MDX (markdown + React) que je souhaite afficher sur mon site. Je vais utiliser la génération automatique et le requêtage GraphQL pour faire cela.

Comme vu dans le tutoriel, je vais réutiliser la même approche que pour un blog.

L'entête du fichier MDX comporte un *frontmatter*, qui sont des métadonnées personnalisable.  Elles sont ensuite suivies par le contenu. Exemple :

```yml
---
title: "Mon article 1"
auteur: "Arsène"
date: 06-04-2022
slug: "/article/mon-article-1"
---

Contenu de mon article....
```

L'approche de développement programatique permet de signifier à Gatsby que l'on souhaite générer une page par article selon le slug défini précédemment `{mdx.frontmatter.slug}.js` qui lui même est dynamique. En effet, la notation en moustaches avec `{ }` fait appel à GraphQL. Dans cette notation, Gatsby utilise le noeud MDX pour récupérer chaque slug différent. Cela équivaut à la requête [allMdx](GraphQL#allMdx).

Le fichier JS contient la page HTML (sous forme JSX) et la requête GraphQL qui rempli les champs. Voici un article pour l'automatisation de création d'articles :

```js
const Article = ({ data }) => {
  return (
    <Layout pageTitle={data.mdx.frontmatter.title}>
      <p>{data.mdx.frontmatter.date}</p>
      <MDXRenderer>
        {data.mdx.body}
      </MDXRenderer>
    </Layout>
  )
}
export const query = graphql`
  query ($id: String) {
    mdx(id: {eq: $id}) {
      frontmatter {
        title
        date(formatString: "MMMM D, YYYY")
      }
      body
    }
  }
`
export default Article
```

Cette page JS + les articles MDX présents dans l'arborescence génèrent automatiquement les articles.

## Créer une liste d'article

J'utilise un filtre sur la requête [allArticles](GraphQL#allArticles) et je boucle sur les résultats :

```js
export default function ArticleList() {

  const data = useStaticQuery(graphql`
    query {
      allMdx(filter: { fileAbsolutePath: { regex: "/articles/" } }, sort: { fields: frontmatter___date, order: DESC }) {
        nodes {
          frontmatter {
            date(formatString: "MMMM D, YYYY")
            title
            slug
            author
          }
          fields {
            locale
          }
          id
          slug
          excerpt
        }
      }
    }
  `)

  return data.allMdx.nodes..map(node => (
    <article key={node.id}>
      <h3>
        <LocalizedLink to={node.frontmatter.slug}>{node.frontmatter.title}</LocalizedLink>
      </h3>
      <p>{node.frontmatter.author + ", " + node.frontmatter.date}</p>
      <small>{node.excerpt}</small>
    </article>
  ))
}
```

# Plusieurs sources de donneés MDX

*[US3: Consulter les articles d'un thème](https://github.com/p0lycarpio/tracs-gatsby/issues/9)*

Pour implémenter un autre type de contenu appellé "thèmes", j'ai décidé de reprendre la même logique qu'avec les articles.

Cependant, le composant `{mdx.slug}.js` ne s'attend pas à créer autre chose que des articles. Donc, lorsque j'ai voulu implémenter un autre type de page générées dynamiquement, les thèmes, Gatsby tombait en erreur lors du build :

```bash
6:15:10 PM: failed Building static HTML for pages - 5.023s
6:15:10 PM: error Building static HTML failed for path "/themes/gilberto-gil/"
```

Cela s'explique car j'ai réutilisé la même logique que pour le développement de la fonctionnalité [Articles générés dynamiquement](#Articles générés dynamiquement). Gatsby génère tous les fichiers MDX par défaut et essaye de générer un article dans le dossier thèmes.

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

Pour palier ce problème, après de nombreuses recherches, j'ai trouvé un article de blog expliquant comment gérer ce cas de plusieurs sources MDX.

Il est donc question ici de faire un routage en fonction du type de fichier MDX. L'ajout d'un nouveau champ dans le MDX permet d'identifier chaque fichier :

```yml
---
title: "Mon article 1"
auteur: ""
type: "articles"
---
```

Pour les thèmes :

```yml
---
titre: "Cinéma"
description: "Blabla"
type: "themes"
---
```

Dans le composant, je rajoute ce champ dans le nom de fichier, comme dans ce cas que j'ai trouvé sur internet : [Gatsby File System Route API: Multiple Source MDX](https://paulie.dev/posts/2021/03/file-system-routes-multi-source-mdx/)

# L'internationalisation

Pouvoir lire du contenu dans plusieurs langues.

## Internationalisation d'articles

*[US5: Lire un article dans une autre langue](https://github.com/p0lycarpio/tracs-gatsby/issues/8)*

L'utilisation du fichier `gatsby-node.js` est privilégiée pour mieux gérer les pages, que la méthode précédente. https://www.gatsbyjs.com/docs/creating-and-modifying-pages/ Cela équivaut à :

```js
const result = await graphql(`
    {
      allMdx: allFile {
        nodes {
          sourceInstanceName
          childMdx {
            frontmatter {
              type
              slug
              theme_id
            }
          }
        }
      }
    }
  `)

  const dataResult = result.data.allMdx.nodes

  dataResult.forEach(node => {
    if (node.sourceInstanceName === "articles") {
      createPage({
        path: node.childMdx.frontmatter.slug,
        component: articleTemplate,
        context: {
          slug: node.childMdx.frontmatter.slug,
        },
      })
    }
```

Après une étude des solutions d'i18n, j'ai trouvé que les plugins officiels [gatsby-theme-i18n](https://www.gatsbyjs.com/plugins/gatsby-theme-i18n/i18n) et [gatsby-theme-i18n-react-i18next](https://www.gatsbyjs.com/plugins/gatsby-theme-i18n-react-i18next/) permettent de répondre au besoin et fournissent des composats utiles comme *LocalizedLink* et *MdxLink*. Gastby fournit également un exemple plus bas niveau d'internationnalisation.

*[US7: Choisir la langue d'un article seulement](https://github.com/p0lycarpio/tracs-gatsby/issues/12)* : implémenter le changement de langue sur un article n'étant pas traduit. Gérer le cas du *fold-back*. Dans le template d'article, je fais une requête par `slug` et par `locale` ; si l'article n'existe pas, je recherche juste par `slug` et propose les autres articles disponibles.
