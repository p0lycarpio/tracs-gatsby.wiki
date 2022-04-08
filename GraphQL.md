Gatsby utilise le GraphQL (langage de requêtage) pour récuperer les données à générer. Les requêtes peuvent être testées sur l'interface que fournit Gatsby à l'adresse http://localhost:8001/___graphql . Elles sont ensuite intègrable dans notre projet avec des fonctions comme [useStaticQuery](https://www.gatsbyjs.com/docs/how-to/querying-data/static-query).

Tutoriel plus général sur le GraphQL suivi : https://www.howtographql.com/

## Créer un noeud dans le schéma GraphQL

*Rarement utilisé mais je souhaitais savoir comment le faire.*

Avec `createNode`, on peut créer un noeud dans le schema GraphQL en lui passant des données. Exemple avec un appel à une API JSON :

```js
const axios = require("axios")

exports.sourceNodes = async ({ actions, createNodeId, createContentDigest }) => {
  const { data } = await axios.get(`https://jsonplaceholder.typicode.com/todos/1`)

  actions.createNode({
    ...data,
    id: createNodeId(data.id),
    internal: {
      type: "jsonpaceholder",
      contentDigest: createContentDigest(data),
    },
  })
```

## Requêtes utiles

### allMdx

Reqûete permettant de récupérer tous les Markdown MDX

```graphql
{
  allMdx {
    nodes {
      id
      frontmatter {
        title
        type
      }
    }
  }
}
```

### allArticles

Récuperer tous les articles

```graphql
{
  allMdx(filter: { fileAbsolutePath: { regex: "/articles/" } }) {
    nodes {
      frontmatter {
        date
        title
        slug
        author
      }
      body
    }
  }
}

```

### allMdx lang

Récuperer tous les articles en anglais

```graphql
{
  allMdx(
    filter: {
      fileAbsolutePath: { regex: "/articles/" }
      fields: { locale: { eq: "en" } }
    }
    sort: { fields: frontmatter___date, order: DESC }
    limit: 5
  ) {
    nodes {
      frontmatter {
        date(formatString: "MMMM D, YYYY")
        title
        slug
      }
      id
      slug
      excerpt
      fields {
        locale
      }
    }
  }
}

```
