Cette page rassemble toutes les fonctionnalités que j'ai voulu implémenter avec Gatsby.

# Pouvoir générer des articles dynamiquement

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

# Intégrer plusieurs sources de donneés MDX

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

Pour palier ce problème, après de nombreuses recherches, j'ai trouvé [un article de blog](https://paulie.dev/posts/2021/03/file-system-routes-multi-source-mdx/) expliquant comment gérer ce cas de plusieurs sources MDX.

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

Dans le composant, je rajoute ce champ dans le nom de fichier. Cette solution qui a été modifié par la suite est toujours consultable sur la branche [feature/multiple-mdx](https://github.com/p0lycarpio/tracs-gatsby/tree/feature/multiple-mdx).

# L'internationalisation

Pouvoir lire du contenu dans plusieurs langues.

## Lire des articles en plusieurs langues

### [US5: Lire un article dans une autre langue](https://github.com/p0lycarpio/tracs-gatsby/issues/8), en fonction de la langue utilisateur

Les articles doivent pouvoir être multilingues et l'utilisateur doit pour changer de langue facilement (via des liens clicables).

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
              lang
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
          locale: node.childMdx.frontmatter.lang
        },
      })
    }
```

Après une étude des solutions d'i18n, j'ai trouvé que les plugins officiels [gatsby-theme-i18n](https://www.gatsbyjs.com/plugins/gatsby-theme-i18n) et [gatsby-theme-i18n-react-i18next](https://www.gatsbyjs.com/plugins/gatsby-theme-i18n-react-i18next/) permettent de répondre au besoin et fournissent des composats utiles comme *LocalizedLink* et *MdxLink*. Gastby fournit également [un exemple plus bas niveau ](https://github.com/gatsbyjs/gatsby/tree/master/examples/using-i18n)d'internationnalisation qu'il pourra être utile dans un second temps (en dehors du POC).

Cette requête permet de récupérer un article et ses traductions en fonction de sa `locale` et de son `frontmatter.slug` :

```graphql
  query ($locale: String!, $slug: String!) {
    mdx(fields: { locale: { eq: $locale } }, frontmatter: { slug: { eq: $slug } }) {
      frontmatter {
        slug
        title
      }
      body
      slug
    }
    allMdx(filter: { frontmatter: { slug: { eq: $slug } } }) {
      nodes {
        fields {
          locale
        }
        frontmatter {
          title
        }
        body
      }
    }
  }
```

`$locale` et `$slug` sont des variables passées au composant par `context`, du fichier `gatsby-node.js`.

### Internationnalisation de l'interface

Les traductions de l'interface et la configuration sont stockés dans le dossier i18n :

```
.
├── config.json
└── react-i18next
    ├── en
    │   └── index.json
    └── fr
        └── index.json
```

Exemple de ce qe contient fr/index.json :

```yml
{
  "welcome": "Bienvenue à bord !",
  "description": "Transatlantic Cultures décrypte la mécanique des échanges culturels qui se sont développés, depuis la fin du XVIIIe siècle, entre l’Europe, l’Afrique et les Amériques. Des mathématiques à la makossa, de Frederick Douglass à Gilberto Gil, des Expositions universelles aux Jeux Olympiques, immergez-vous dès maintenant dans la richesse et la diversité des mondes atlantiques.",
  "themes": "Thèmes",
  "article404": "Article non trouvé",
  "article404msg": "L'article demandé dans cette langue n'a pas encore été traduit",
  "dispo": "Il est tout de même disponible en : ",
  "articles_title": "Articles de A à Z"
}
```

Ensuite, grâce à l'extension [gatsby-theme-i18n-react-i18next](https://www.gatsbyjs.com/plugins/gatsby-theme-i18n-react-i18next/), je peux appeler la fonction `useTranslation()`  pour ensuite afficher l'interface dynamiquement :

```js
const IndexPage = () => {
  const { t } = useTranslation("index")

  return (
    <main>
      <Layout page="/">
        <h1>{t("welcome")}</h1>
        <p>{t("description")}</p>
        <br></br>
        <h2>Articles</h2>
        <ArticleList />
      </Layout>
    </main>
  )
}

export default IndexPage
```

Le composant "Lang" que j'ai créé utilise des liens localisés et renvoie vers la page actuelle mais dans la langue demandée.

### [US7: Choisir la langue d'un article seulement](https://github.com/p0lycarpio/tracs-gatsby/issues/12), fallback d'articles

Implémentation du changement de langue sur un article n'étant pas traduit. Gérer le cas du *fold-back*. Dans le template d'article, je fais une requête par `slug` et par `locale` ; si l'article n'existe pas, je recherche juste par `slug` et propose les autres articles disponibles. Cela ce fait simplement en testant si le retour de la requête GraphQL est non vide :

```js
if (!data.mdx) {
      return (
        <main>
          <Layout>
            <h1>{t("article404")}</h1> // Affiche un titre localisé de "Article non trouvé"
            <div>
              <p>{t("article404msg")}</p> // Message
              <p>
                {t("dispo")}
// On boucle sur les articles dispo dans les autres langues pour les proposer au lecteur
                {data.allMdx.nodes.map(article => (
                  <span key={article.id}>
                    <button onClick={event => callArticle(article.fields.locale, event)}>
                      {article.fields.locale.toUpperCase()}
                    </button>
                    {` `}
                  </span>
                ))}
              </p>
            </div>
          </Layout>
        </main>
      )
```

# Consulter des articles par thème

[US3: Consulter les articles d'un thème #9](https://github.com/p0lycarpio/tracs-gatsby/issues/9)

La démarche est similaire que pour la liste d'articles (voir plus haut) mais on fait cela avec les thèmes.

Avec l'i18n, l'élément du backlog [Fonction filtre pour les article #14](https://github.com/p0lycarpio/tracs-gatsby/issues/14) est apparu. L'utilisation d'une requête GRaphQL avec `group` permet ensuite de faire le traitement voulu :

```graphql
allMdx(filter: { fileAbsolutePath: { regex: "/articles/" }, frontmatter: { theme_id: { eq: $theme_id } } }) {
      group(field: frontmatter___slug) {
        nodes {
          frontmatter {
            date
            title
            slug
            author
            lang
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
```

La fonction créé à été ajoutée dans un fichier commun qui regroupera les fonctions utiles :

```js
/**
 * Obtenir une liste d'article dans la langue désirée. Sinon, renvoie l'article dans la langue disponible.
 * @param  {Object} articlesGroupedList Retour de la query GraphQL **grouppée**
 * @param  {String} currentLocale Langue souhaitée. Code à 2 lettres ex: "fr"
 * @return {Array} Tableau d'objets de tous les articles
 */
export function filterArticlesByLocale(articlesGroupedList, currentLocale) {
  const results = []

  articlesGroupedList.forEach(article_group => {
    // One locale only
    if (article_group.nodes.length === 1) {
      results.push(article_group.nodes[0])
    }
    // Select user locale
    else {
      let selected_article = undefined
      article_group.nodes.forEach(article => {
        if (article.frontmatter.lang === currentLocale) {
          selected_article = article
        }
      })
      // English fallback
      if (selected_article === undefined) {
        article_group.nodes.forEach(article => {
          if (article.frontmatter.lang === "en") {
            selected_article = article
          }
        })
      }
      // Last fallback
      if (selected_article === undefined) {
        selected_article = article_group.nodes[0]
      }
      // There is a result !
      results.push(selected_article)
    }
  })
  return results
}
```

Je peux ensuite l'appeller comme ceci (dans un useEffect dans le cas présent, pour les thèmes) :

```js
  React.useEffect(() => {
    const articlesTheme = filterArticlesByLocale(data.allMdx.group, locale)
    const results = sortArticles(articlesTheme, "date")
    setArticles(results)
  }, [data.allMdx.group, locale])
```

# Implémenter une recherche

[US4: Rechercher un contenu #7](https://github.com/p0lycarpio/tracs-gatsby/issues/7) 

On souhaite pouvoir recherche des articles disponible sur le site via une barre.

Pour cette fonctionnalité, il y a plusieurs moyens de faire. On peut faire appel à un service externe comme Algolia ou l'intégrer à un Elasticsearch que l'on a sur un serveur. Voir : [Adding Search - Gatsby](https://www.gatsbyjs.com/docs/how-to/adding-common-features/adding-search/)

Etant donné qu'on veut éviter de maintenir plusieurs services et que l'on a fait le choix de faire le parti pris du "tout généré", je vais mettre en place une recherche client-side.

2 solutions via des plugins existants se sont proposées à moi :

- [gatsby-plugin-elasticlunr-search](https://www.gatsbyjs.com/plugins/@gatsby-contrib/gatsby-plugin-elasticlunr-search)

- [gatsby-plugin-local-search](https://www.gatsbyjs.com/plugins/gatsby-plugin-local-search)

J'ai décidé de tester les 2 ([sur des branches différentes](https://github.com/p0lycarpio/tracs-gatsby/branches)) pour avoir un meilleur aperçu de ce que propose chaque solution et quelle est la plus adaptée.

Après développement, j'ai décidé de retenir la seconde option. Elle me paraît plus clair à comprendre et à développer et permet de créer plusieurs indexes de recherches. Exemple avec les articles. On créé un index article dans `gatsby-config.js` :

```js
{
      // https://github.com/angeloashmore/gatsby-plugin-local-search
      resolve: `gatsby-plugin-local-search`,
      options: {
        name: "articles",
        engine: "flexsearch",
        query: `
          {
            allMdx(filter: { fileAbsolutePath: { regex: "/articles/" }}) {
              nodes {
                id
                frontmatter {
                  title
                  author
                  date
                  slug
                  lang
                }
              }
            }
          }
        `,
        ref: "id", // Unique id
        index: ["title", "author", "theme_id"], // Fields to index
        store: ["title", "id", "lang", "slug", "author"],
        // map the result from the GraphQL query
        normalizer: ({ data }) =>
          data.allMdx.nodes.map(node => ({
            id: node.id,
            slug: node.frontmatter.slug,
            title: node.frontmatter.title,
            author: node.frontmatter.author,
            lang: node.frontmatter.lang,
          })),
      },
      engineOptions: "performance", // On peut spécifier le type de recherche !
    },
```

Cet index apparaît ensuite comme noeud dans notre GraphQL, sous le nom de "allLocalSearchArticles" :

![Index d'articles](https://raw.githubusercontent.com/wiki/p0lycarpio/tracs-gatsby/search-index.png)

On peut ensuite y faire appel dans un composant de recherche :

```js
const SearchBar = () => {
  const data = useStaticQuery(graphql`
    query {
      allLocalSearchArticles {
        nodes {
          id
          store
          index
        }
      }
    }
  `)

  const index = data.allLocalSearchArticles.nodes[0].index
  const store = data.allLocalSearchArticles.nodes[0].store

  const [query, setQuery] = useState("")
  const results = useFlexSearch(query, index, store) // https://github.com/angeloashmore/react-use-flexsearch

  return (
    <div style={{ marginTop: 16 }}>
      <input
        value={query}
        onChange={e => {
          setQuery(e.target.value)
        }}
      />
      <ul style={resultsStyle}>
        {results.map(result => (
          <li key={result.id}>
            <LocalizedLink to={result.slug} language={result.lang}>
              {result.title}
            </LocalizedLink>
            <span>{result.lang ? " (" + result.lang + ") " : ""}</span>
            <small>{result.author ? result.author : ""}</small>
          </li>
        ))}
      </ul>
    </div>
  )
}

export default SearchBar
```

Cette solution "local-plugin-search"  est plus simple et plus puissante que celle que j'ai testée avant, c'est la raison pour laquelle je la retiens.
