J'ai décidé de déployer mon site en temps réel dans le cloud, en utilisant le service Netlify. Il a la particularité d'être conçu pour déployer des projets web, et est assez agnostique concernant les frameworks utilisés.

Netlify propose une offre gratuite très permissive et possède une très bonne intégration avec Github et mon projet. En effet, Netlify va se charger dans mon cas de `build` mon code depuis Github et va ensuite le servir sur le web.

## Mise en place

Après m'être identifié sur le service, puis avoir connecté mon dépôt Github, j'ai créé une nouvelle application. Netlify détecte automatiquement le type de projet en fonction du code présent dans le dépôt.

<img src="https://www.netlify.com/v3/img/blog/deploy_settings.png" title="" alt="Capture Netlify create project" width="312">

Ensuite, Netlify construit automatiquement le projet, à chaque commit dans la branche `master` :

<img src="https://www.netlify.com/v3/img/blog/deploy_progress.png" title="" alt="Building" width="403">

Voici le résultat : https://tracs-polycarpio.netlify.app/fr/

### Bug rencontrés

Lors du projet, j'ai du faire face à une erreur de build :

```json
{"errorType":"Runtime.ImportModuleError","errorMessage":"Error: Cannot find module '/var/task/.cache/page-ssr'\nRequire stack:\n- /var/task/.netlify/functions-internal/__dsg/__dsg.js\n- /var/task/__dsg.js\n- /var/runtime/UserFunction.js\n- /var/runtime/index.js","trace":["Runtime.ImportModuleError: Error: Cannot find module '/var/task/.cache/page-ssr'","Require stack:","- /var/task/.netlify/functions-internal/__dsg/__dsg.js","- /var/task/__dsg.js","- /var/runtime/UserFunction.js","- /var/runtime/index.js","    at _loadUserApp (/var/runtime/UserFunction.js:202:13)","    at Object.module.exports.load (/var/runtime/UserFunction.js:242:17)","    at Object.<anonymous> (/var/runtime/index.js:43:30)","    at Module._compile (internal/modules/cjs/loader.js:1085:14)","    at Object.Module._extensions..js (internal/modules/cjs/loader.js:1114:10)","    at Module.load (internal/modules/cjs/loader.js:950:32)","    at Function.Module._load (internal/modules/cjs/loader.js:790:12)","    at Function.executeUserEntryPoint [as runMain] (internal/modules/run_main.js:75:12)","    at internal/main/run_main_module.js:17:47"]}
```

Après investigation, j'ai du mettre à jour le paquet `@netlify/plugin-gatsby` dans Netlify, qui permet de construire correctement le livrable. Pour optimiser également le déploiement, j'ai rajouté `gatsby-plugin-netlify` à mon projet Node et dans le fichier `gatsby-config.js`. Ce paquet permet entre autre de fournir des fonctionnalités avancées comme le SSR, DSG ou encore l'optimisation du cache.

<img title="" src="https://raw.githubusercontent.com/wiki/p0lycarpio/tracs-gatsby/netlify-gatsby-plugin.png" alt="Mise à jour du paquet" width="568">

### Améliorations possibles

Mon projet Netlify à été configuré depuis l'interface web, mais en lisant la documentation je me suis également rendu compte qu'il était possible de configurer entièrement par fichier de configuration `netlify.toml`. [File-based configuration | Netlify Docs](https://docs.netlify.com/configure-builds/file-based-configuration/)

# Netlify CMS

Au cours de la réalisation des fonctionnalités liés à l'i18n le besoin d'édition de Markdown s'est fait ressentir. L'entreprise Netlify produit également un service open-source appelé [Netlify CMS](https://www.netlifycms.org/). Netlify est un CMS headless, cela signifie qu'il fournit une interface d'administration pour les rédacteurs sans construire le front du site. Il permet également de pousser directement le contenu édité dans un dépôt Git. Cette fonctionnalité m'a intéressé car il permet de répondre à un besoin que Cyrille à exprimé.

Après installation des paquets : `netlify-cms-app` et `gatsby-plugin-netlify-cms` j'ai créé le fichier de configuration `/static/admin/config.yml` :

```yml
backend:
  name: git-gateway
  branch: main

local_backend: true

i18n:
  structure: multiple_files
  locales: [en, fr, pt, es]

media_folder: "static/images/uploads"

collections:
  - name: "articles"
    label: "Articles"
    folder: "content/articles"
    summary: "{{fields.title}} ({{fields.lang}}) - {{fields.author}}"
    create: true
    i18n: true
    identifier_field: slug
    media_folder: "assets"
    path: "{{title}}/index"
    slug: "index"
    extension: "md"
    format: "frontmatter"
    preview_path: "{{fields.lang}}/{{fields.slug}}"
    fields:
      - { label: "Titre", name: "title", widget: "string", required: true, i18n: true }
      - { label: "Date", name: "date", widget: "datetime" }
[...]
```

Cela créé l'URL [/admin](https://tracs-polycarpio.netlify.app/admin) avec les champs et paramètres définis. Voici le résultat dans l’éditeur :

![Netlify CMS](https://raw.githubusercontent.com/wiki/p0lycarpio/tracs-gatsby/netlify-cms.png)
