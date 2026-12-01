# Ovia Inc — Schema.org (fork of schemaorg/schemaorg)

![Ovia Inc — Schema.org icon from the upstream project assets](docs/schemaicon.png)

We maintain this fork of [schemaorg/schemaorg](https://github.com/schemaorg/schemaorg), the project repository behind Schema.org: all of the schemas, examples, and software used to publish the Schema.org vocabulary. The vocabulary gives the web a shared, machine-readable way to describe things: organisations, products, services, events, places, creative work, and much more, in formats such as JSON-LD, Microdata, and RDFa, so that search engines and other data consumers can read a page as structured data rather than as text alone. Upstream credit: the Schema.org project, its steering group, and the W3C Schema.org Community Group and contributors. Licence: Apache-2.0 (see LICENSE).

**Our main site:** https://oviainc.github.io/ai-services/

**Upstream repository:** https://github.com/schemaorg/schemaorg

## What this is

The vocabulary source itself, held as working files rather than as a finished website:

- `data/schema.ttl`, the main schemas file, written in W3C RDFS in RDF/Turtle format, with per-topic example files beside it (`data/*examples.txt`) covering areas from hotels, books, and courses to invoices, datasets, menus, and video games.
- `data/releases/` and `versions.json`, the release record: the fork snapshot carries schema version 29.4, released December 8, 2025, at the top of a release log that runs back to version 7.0 in 2020.
- `software/`, the publishing software (Python, with the supporting application imported as the `sdopythonapp` submodule) that builds a static copy of the Schema.org site for review and release, plus `docs/` and `templates/` for the published documentation.
- Supporting vocabulary files such as `data/mappings.ttl` and `data/extdefs.jsonld`, which record how Schema.org terms align with external vocabularies.

The published vocabulary lives at https://schema.org/, the homepage already recorded on this fork, verified live at this pass. Upstream carries about 6,316 stars and 975 forks at the time of this pass, and the project makes a formal release every month or so after review by the Schema.org Steering Group and the wider community, per the upstream notes preserved below.

## Story

Schema.org launched in 2011 as a shared vocabulary project, and the upstream GitHub repository opened on January 30, 2014, as the place where every change to the site is discussed and made. The upstream README preserved below records the working style that shaped the vocabulary: simple, backwards-compatible improvements to existing terms are favoured over new vocabulary, new terms need evidence that a consuming application will use the data, and local coherence, a sensible way to describe a common situation, wins over global elegance. Terms often arrive in a Pending area first, gather feedback, and then settle into the core vocabulary through the release process.

We forked the project on January 18, 2026, at the January 16, 2026 snapshot (tip commit e5f59b2, an example and documentation update for member tiers), into the knowledge and research group of the Oviainc collection. In role, this fork is the structured-data shelf of that group: where the general reference shelf maps tools and the company-landscape shelf maps companies, this fork holds the vocabulary that describes both: the shared terms a site, a dataset, or an agent uses to say what a thing is in a form machines can act on.

What we evaluate here is the vocabulary as a working input, with its limits kept visible:

- **Coverage for business descriptions**: how completely the core and Pending terms describe the things our sites and client-facing pages need to state: an organisation, its services and offers, locations, events, frequently asked questions, and articles, and where the vocabulary still leaves gaps.
- **Examples as the practical layer**: the per-topic example files show each term in JSON-LD, Microdata, and RDFa in real page situations; the examples, more than the term definitions alone, show what correct structured data looks like when published.
- **Release discipline as a pattern**: a dated release log, release snapshots held in the repository, staging previews, and a monthly-or-so cadence governed by a steering group: a long-running example of a shared vocabulary changing without breaking the pages that already use it.
- **Alignment files**: `mappings.ttl` and the extension definitions show how one vocabulary maps onto others, the same alignment problem that appears whenever two datasets or two agent tools describe the same thing with different terms.

Where the project fits our work:

- **AI agents**: agents act on structured descriptions of the world; a shared vocabulary for organisations, products, actions, and events is part of how agent-readable pages and tool outputs stay unambiguous.
- **Context engineering**: structured data is context in its most disciplined form: typed terms with defined meanings, held in files that both people and machines can check, rather than meaning carried by prose alone.
- **Business intelligence and data**: the vocabulary underpins knowledge-graph and dataset work, and the term and mapping files are a reference when a dataset needs a public, stable set of types and properties instead of a private one.
- **Virtual production**: a lighter fit: the vocabulary carries media and creative-work terms (video, broadcast, music, and screening events all appear in the examples), and the shelf is a first check when a production page or catalogue needs structured descriptions.

The direct line to our own work is search: the ai-services site and the wider site family rely on structured data so that search engines read each page correctly, and this fork is the reference shelf that work checks against: the plan for this pass records the fork exactly that way, as relevant to the SEO work on ai-services and otherwise a reference.

## Modifications by Ovia Inc

Documentation only. Upstream schemas, examples, and software are unchanged from the fork point, except for documentation notes added in November 2026: a modification reference on November 4, 2026, replaced by this expanded treatment (Ovia section, story, picture, and repository details) on November 22, 2026. Where a later commit in this repository says otherwise, that commit governs.

## Sync status

Synced to upstream on November 30, 2026. This fork was taken on January 18, 2026 at the January 16, 2026 snapshot (tip commit e5f59b2) and carried documentation commits of our own from November 2026 (a modification reference on November 4, 2026, replaced and expanded on November 22, 2026). Upstream moved ahead by 110 commits after the fork point. On November 30, 2026 the fork was synced to upstream schemaorg/schemaorg by merging the upstream main branch, and the fork now stands at 0 behind upstream, carrying the current upstream vocabulary, examples, and software. The Ovia header above was preserved through the sync and re-applied on top of the current upstream README, so the upstream body below is the current upstream version.

## Related repositories

- [ai-services](https://github.com/Oviainc/ai-services): our flagship site: AI agents, machine learning in production, and AI products for business; the structured-data and SEO work there is the main consumer of this shelf
- [artificial-intelligence](https://github.com/Oviainc/artificial-intelligence): our learning and reference hub, with guides across agents, context engineering, data, and virtual production
- [Ovias-Fork-The-book-of-secret-knowledge](https://github.com/Oviainc/Ovias-Fork-The-book-of-secret-knowledge): the general reference shelf of the knowledge and research group: a curated collection of lists, manuals, cheatsheets, and tools for operators
- [oviainc-open-source-companies](https://github.com/Oviainc/oviainc-open-source-companies): the company-landscape shelf of the knowledge and research group: a generated list of open source startups funded by Y Combinator
- [Agent-Reach-ovia-inc](https://github.com/Oviainc/Agent-Reach-ovia-inc): the outward read layer of the knowledge and research shelf: internet reach across social platforms, search, and code hosts without API fees

## Working with us

Start from our site: https://oviainc.github.io/ai-services/, the contact form there is the fastest way to reach us.

## Licence

Apache-2.0, as recorded in the LICENSE file in this fork and upstream. Upstream credit remains with the Schema.org project and contributors; regarding Creative Commons and open-source licensing for documents and software, upstream points to the FAQ entry preserved in the README below.

---

Ovia Inc — Artificial Intelligence & Context Engineering. Based in Canada, working wherever the work is.

## Languages

The OVIA header in French and Spanish follows; the upstream body below stands in its original English.

### OVIA en français

# Ovia Inc — Schema.org (bifurcation de schemaorg/schemaorg)

Nous maintenons cette bifurcation de [schemaorg/schemaorg](https://github.com/schemaorg/schemaorg), le dépôt du projet derrière Schema.org : l'ensemble des schémas, des exemples et des logiciels servant à publier le vocabulaire Schema.org. Ce vocabulaire donne au Web une manière partagée et lisible par machine de décrire les choses : organisations, produits, services, événements, lieux, œuvres créatives et bien plus, dans des formats comme JSON-LD, Microdata et RDFa, afin que les moteurs de recherche et les autres consommateurs de données lisent une page comme des données structurées plutôt que comme du texte seul. Crédit en amont : le projet Schema.org, son groupe de pilotage, le groupe communautaire Schema.org du W3C et les contributeurs. Licence : Apache-2.0 (voir LICENSE).

**Notre site principal :** https://oviainc.github.io/ai-services/

**Dépôt en amont :** https://github.com/schemaorg/schemaorg

#### Ce que c'est

La source du vocabulaire elle-même, conservée comme fichiers de travail plutôt que comme site Web fini :

- `data/schema.ttl`, le fichier principal des schémas, écrit en RDFS du W3C au format RDF/Turtle, avec des fichiers d'exemples par sujet à ses côtés (`data/*examples.txt`) couvrant des domaines allant des hôtels, livres et cours aux factures, jeux de données, menus et jeux vidéo.
- `data/releases/` et `versions.json`, le registre des versions : l'instantané de la bifurcation portait la version 29.4 du schéma, parue le 8 décembre 2025, au sommet d'un journal de versions qui remonte à la version 7.0 en 2020.
- `software/`, le logiciel de publication (Python, avec l'application de soutien importée comme sous-module `sdopythonapp`) qui construit une copie statique du site Schema.org pour examen et publication, plus `docs/` et `templates/` pour la documentation publiée.
- Les fichiers de vocabulaire de soutien comme `data/mappings.ttl` et `data/extdefs.jsonld`, qui consignent la correspondance entre les termes Schema.org et les vocabulaires externes.

Le vocabulaire publié vit à https://schema.org/, la page d'accueil déjà consignée sur cette bifurcation et vérifiée en direct lors de ce passage. Le projet en amont compte environ 6 316 étoiles et 975 bifurcations au moment de ce passage, et il fait paraître une version officielle environ chaque mois, après examen par le groupe de pilotage de Schema.org et la communauté élargie, selon les notes en amont conservées ci-dessous.

#### Récit

Schema.org a été lancé en 2011 comme projet de vocabulaire partagé, et le dépôt GitHub en amont a ouvert le 30 janvier 2014, comme l'endroit où chaque changement au site est discuté et apporté. Le style de travail consigné dans le README en amont ci-dessous a façonné le vocabulaire : les améliorations simples et rétrocompatibles aux termes existants sont préférées au nouveau vocabulaire, les nouveaux termes exigent la preuve qu'une application consommatrice utilisera les données, et la cohérence locale, une manière sensée de décrire une situation courante, l'emporte sur l'élégance globale. Les termes arrivent souvent d'abord dans une zone Pending, recueillent les retours, puis s'établissent dans le vocabulaire de base par le processus de publication.

Nous avons bifurqué le projet le 18 janvier 2026, à l'instantané du 16 janvier 2026 (commit de tête e5f59b2, une mise à jour d'exemple et de documentation pour les paliers d'adhésion), dans le groupe connaissances et recherche de la collection Oviainc. Dans son rôle, cette bifurcation est l'étagère des données structurées de ce groupe : là où l'étagère de référence générale cartographie les outils et où l'étagère du paysage des entreprises cartographie les sociétés, cette bifurcation détient le vocabulaire qui décrit les deux, les termes partagés qu'un site, un jeu de données ou un agent utilise pour dire ce qu'est une chose sous une forme que les machines peuvent exploiter.

Ce que nous évaluons ici, c'est le vocabulaire comme intrant de travail, avec ses limites gardées visibles :

- **Couverture des descriptions d'entreprise :** dans quelle mesure les termes de base et Pending décrivent complètement les choses que nos sites et nos pages destinées aux clients doivent énoncer : une organisation, ses services et offres, ses lieux, ses événements, ses questions fréquentes et ses articles, et là où le vocabulaire laisse encore des vides.
- **Les exemples comme couche pratique :** les fichiers d'exemples par sujet montrent chaque terme en JSON-LD, Microdata et RDFa dans de vraies situations de page; les exemples, plus que les seules définitions des termes, montrent à quoi ressemblent des données structurées correctes une fois publiées.
- **La discipline de publication comme modèle :** un journal de versions daté, des instantanés de versions conservés dans le dépôt, des aperçus de prépublication et un rythme d'environ une version par mois régi par un groupe de pilotage : un exemple de longue date d'un vocabulaire partagé qui change sans briser les pages qui l'utilisent déjà.
- **Les fichiers d'alignement :** `mappings.ttl` et les définitions d'extensions montrent comment un vocabulaire correspond à d'autres, le même problème d'alignement qui apparaît chaque fois que deux jeux de données ou deux outils d'agent décrivent la même chose avec des termes différents.

Là où le projet s'insère dans notre travail :

- **Agents IA :** les agents agissent sur des descriptions structurées du monde; un vocabulaire partagé pour les organisations, les produits, les actions et les événements fait partie de la manière dont les pages et les sorties d'outils lisibles par les agents restent sans ambiguïté.
- **Ingénierie de contexte :** les données structurées sont le contexte dans sa forme la plus disciplinée : des termes typés aux sens définis, conservés dans des fichiers que les personnes et les machines peuvent vérifier, plutôt qu'un sens porté par la prose seule.
- **Intelligence d'affaires et données :** le vocabulaire sous-tend le travail sur les graphes de connaissances et les jeux de données, et les fichiers de termes et de correspondances servent de référence quand un jeu de données a besoin d'un ensemble public et stable de types et de propriétés plutôt que d'un ensemble privé.
- **Production virtuelle :** un ajustement plus léger : le vocabulaire porte des termes de médias et d'œuvres créatives (vidéo, diffusion, musique et événements de projection figurent tous dans les exemples), et l'étagère est une première vérification quand une page ou un catalogue de production a besoin de descriptions structurées.

Le lien direct avec notre propre travail est la recherche : le site ai-services et la famille de sites élargie comptent sur les données structurées pour que les moteurs de recherche lisent chaque page correctement, et cette bifurcation est l'étagère de référence contre laquelle ce travail se vérifie; le plan de ce passage consigne la bifurcation exactement ainsi, comme pertinente au travail de référencement sur ai-services et par ailleurs comme référence.

### OVIA en español

# Ovia Inc — Schema.org (bifurcación de schemaorg/schemaorg)

Mantenemos esta bifurcación de [schemaorg/schemaorg](https://github.com/schemaorg/schemaorg), el repositorio del proyecto detrás de Schema.org: todos los esquemas, ejemplos y software utilizados para publicar el vocabulario de Schema.org. El vocabulario ofrece a la web una forma compartida y legible por máquina de describir cosas: organizaciones, productos, servicios, eventos, lugares, obras creativas y mucho más, en formatos como JSON-LD, Microdata y RDFa, para que los motores de búsqueda y otros consumidores de datos lean una página como datos estructurados y no solo como texto. Crédito original: el proyecto Schema.org, su grupo directivo, el Grupo Comunitario Schema.org del W3C y los colaboradores. Licencia: Apache-2.0 (ver LICENSE).

**Nuestro sitio principal:** https://oviainc.github.io/ai-services/

**Repositorio original:** https://github.com/schemaorg/schemaorg

#### Qué es esto

La fuente del vocabulario en sí, conservada como archivos de trabajo y no como un sitio web terminado:

- `data/schema.ttl`, el archivo principal de esquemas, escrito en RDFS del W3C en formato RDF/Turtle, con archivos de ejemplos por tema junto a él (`data/*examples.txt`) que cubren áreas desde hoteles, libros y cursos hasta facturas, conjuntos de datos, menús y videojuegos.
- `data/releases/` y `versions.json`, el registro de versiones: la instantánea de la bifurcación llevaba la versión 29.4 del esquema, publicada el 8 de diciembre de 2025, en la cima de un registro de versiones que se remonta a la versión 7.0 en 2020.
- `software/`, el software de publicación (Python, con la aplicación de apoyo importada como el submódulo `sdopythonapp`) que construye una copia estática del sitio de Schema.org para revisión y publicación, además de `docs/` y `templates/` para la documentación publicada.
- Archivos de vocabulario de apoyo como `data/mappings.ttl` y `data/extdefs.jsonld`, que registran cómo se alinean los términos de Schema.org con vocabularios externos.

El vocabulario publicado vive en https://schema.org/, la página de inicio ya registrada en esta bifurcación y verificada en vivo en esta pasada. El proyecto original suma unas 6.316 estrellas y 975 bifurcaciones en el momento de esta pasada, y publica una versión formal aproximadamente cada mes, tras la revisión del Grupo Directivo de Schema.org y de la comunidad en general, según las notas originales conservadas más abajo.

#### Historia

Schema.org se lanzó en 2011 como un proyecto de vocabulario compartido, y el repositorio original de GitHub se abrió el 30 de enero de 2014, como el lugar donde se discute y se realiza cada cambio del sitio. El estilo de trabajo registrado en el README original conservado más abajo dio forma al vocabulario: se favorecen las mejoras simples y retrocompatibles de los términos existentes frente al vocabulario nuevo, los términos nuevos necesitan evidencia de que una aplicación consumidora utilizará los datos, y la coherencia local, una forma sensata de describir una situación común, gana frente a la elegancia global. Los términos suelen llegar primero a un área Pending, recogen comentarios y luego se establecen en el vocabulario central mediante el proceso de publicación.

Bifurcamos el proyecto el 18 de enero de 2026, en la instantánea del 16 de enero de 2026 (commit de cabeza e5f59b2, una actualización de ejemplo y documentación para los niveles de membresía), dentro del grupo de conocimiento e investigación de la colección Oviainc. En su función, esta bifurcación es el estante de datos estructurados de ese grupo: donde el estante general de referencia mapea herramientas y el estante de panorama de empresas mapea compañías, esta bifurcación guarda el vocabulario que describe a ambos, los términos compartidos que un sitio, un conjunto de datos o un agente usa para decir qué es una cosa en una forma sobre la que las máquinas pueden actuar.

Lo que evaluamos aquí es el vocabulario como insumo de trabajo, con sus límites a la vista:

- **Cobertura de descripciones de negocio:** con qué completitud los términos centrales y Pending describen las cosas que nuestros sitios y páginas orientadas al cliente necesitan enunciar: una organización, sus servicios y ofertas, ubicaciones, eventos, preguntas frecuentes y artículos, y dónde el vocabulario aún deja vacíos.
- **Los ejemplos como capa práctica:** los archivos de ejemplos por tema muestran cada término en JSON-LD, Microdata y RDFa en situaciones reales de página; los ejemplos, más que las definiciones de los términos por sí solas, muestran cómo se ven los datos estructurados correctos cuando se publican.
- **La disciplina de publicación como patrón:** un registro de versiones con fechas, instantáneas de versiones guardadas en el repositorio, vistas previas de preparación y una cadencia de aproximadamente una versión al mes gobernada por un grupo directivo: un ejemplo de larga trayectoria de un vocabulario compartido que cambia sin romper las páginas que ya lo usan.
- **Archivos de alineación:** `mappings.ttl` y las definiciones de extensiones muestran cómo un vocabulario se corresponde con otros, el mismo problema de alineación que aparece cada vez que dos conjuntos de datos o dos herramientas de agente describen lo mismo con términos diferentes.

Dónde encaja el proyecto en nuestro trabajo:

- **Agentes de IA:** los agentes actúan sobre descripciones estructuradas del mundo; un vocabulario compartido de organizaciones, productos, acciones y eventos es parte de cómo las páginas legibles por agentes y las salidas de herramientas se mantienen sin ambigüedad.
- **Ingeniería de contexto:** los datos estructurados son el contexto en su forma más disciplinada: términos tipados con significados definidos, guardados en archivos que tanto las personas como las máquinas pueden comprobar, en lugar de un significado transportado solo por la prosa.
- **Inteligencia de negocios y datos:** el vocabulario sustenta el trabajo con grafos de conocimiento y conjuntos de datos, y los archivos de términos y correspondencias son una referencia cuando un conjunto de datos necesita un conjunto público y estable de tipos y propiedades en lugar de uno privado.
- **Producción virtual:** un encaje más ligero: el vocabulario incluye términos de medios y obras creativas (video, transmisión, música y eventos de proyección aparecen en los ejemplos), y el estante es una primera comprobación cuando una página o un catálogo de producción necesita descripciones estructuradas.

La línea directa con nuestro propio trabajo es la búsqueda: el sitio ai-services y la familia más amplia de sitios dependen de los datos estructurados para que los motores de búsqueda lean cada página correctamente, y esta bifurcación es el estante de referencia contra el que se comprueba ese trabajo; el plan de esta pasada registra la bifurcación exactamente así, como relevante para el trabajo de SEO en ai-services y, en lo demás, como referencia.

---

# Welcome to Schema.org

[![CI Tests Shield](https://github.com/schemaorg/schemaorg/actions/workflows/ci_tests.yml/badge.svg)](https://github.com/schemaorg/schemaorg/actions)

# Important Links and Official Channels

- [The Schema.org Website (https://schema.org/)](https://schema.org/)
- [The Schema.org Blog (https://blog.schema.org/)](https://blog.schema.org/)
- [Releases and Release History (https://schema.org/docs/releases.html)](https://schema.org/docs/releases.html)

# Introduction

This is the Schema.org project repository. It contains all the schemas, examples and software used to publish Schema.org. For the site itself, please see [Schema.org](https://schema.org/) instead.

Note: Much of the supporting software is imported from a sub-module: 'sdopythonapp'

Issues and proposals are managed here by collaborators around the project, especially participants of the [W3C Schema.org Community Group](https://www.w3.org/community/schemaorg/). If you are interested in participating please
join the group at the [W3C](https://www.w3.org/community/schemaorg/), introduce yourself and find or file issues here that engage your interest. If you are new to Git and Github, there's a useful [introduction to Github](https://www.w3.org/2006/tools/wiki/Github) in the W3C Wiki.

There are also continuous integration tests to check incoming pull requests.

[Issue #1](https://github.com/schemaorg/schemaorg/issues/1) in Github is an entry point for release planning. It
should provide an overview of upcoming work in terms of broad themes, specific issues and release milestones.

[Issue #1](https://github.com/schemaorg/schemaorg/issues/1) will link to per-release entry points, or else navigate issues via label or milestone within Github.
Every change to the site comes via discussions here. Substantive changes are recorded in our [release notes](https://schema.org/docs/releases.html).
A preview of the [draft new release notes](https://staging.Schema.org/docs/releases.html) can be found as part of the test site for our next release.
Every month or so, after final review by the Schema.org Steering Group and wider community, we make a formal release.

Regarding CC and opensource licenses for documents and software, see our [FAQ entry](https://schema.org/docs/faq.html#18).

We have a [blog](https://blog.Schema.org/) for communication of interesting updates to Schema.org.

# Improving schemas

We are always interested in practical suggestions for improvements to Schema.org, and our collection of schemas has been [growing gradually](http://schema.org/docs/releases.html) since our launch in 2011.

We try to [prioritize](https://lists.w3.org/Archives/Public/public-schemaorg/2015Dec/0016.html) simple fixes and improvements to our existing schemas, examples and documentation over the addition of new vocabulary, and we are most likely to add new schemas when there is evidence that some (preferably large-scale) consuming application will make use of the data. Consuming applications need not be search engines; software tools e.g. opensource, markup-enriched approaches to web analytics, browser add-ons or cloud tools are all rich areas for exploration and collaboration. The important thing is that there should be some reasonable expectation of data consumers making good use of the changes. It is not sufficient to justify additions on the basis that search engines generally try to use Schema.org-based structured data. Smaller changes, and backwards-compatible changes, are easier to incorporate.

Note that Schema.org does _not_ attempt to capture the full detail of web content; it is necessarily a simplification of a more complex reality. This means that there will be many cases where adding more detail to Schema.org will look possible. However, in the interests of keeping Schema.org simple and usable for publishers and webmasters, we will often choose not to add such detail. Schema.org uses web standards such as JSON-LD, Microdata and RDFa to
allow for [independent extension](http://schema.org/docs/extension.html) (for example, see [GS1's vocabulary](https://ref.gs1.org/voc/)).

We are also highly unlikely to take on large-scale reorganizations of Schema.org's terminology if they are motivated solely by considerations of elegance, "proper modeling", ontological purity or conceptual unification. Although the project founders and team are familiar with - and respectful of - the traditions behind such concerns, the scale, scope and nature of Schema.org have required us to trade elegance and global consistency for a somewhat scruffier notion of incremental evolution and a pragmatic tolerance for a style that would be out of place in a formal ontology. Proposals for unifying cross-domain logic-based knowledge structures may be better received (e.g. in the [Ontolog](https://groups.google.com/g/ontolog-forum) community).

We sometimes introduce types without dedicated property associations, simply for markup usability reasons. In a formal ontology, this is often considered poor modeling. However, logically equivalent structures can result in many more errors from publishers/webmasters unfamiliar with the underlying formal concepts behind JSON-LD or RDF/S. Schema.org is not a closed system, and other initiatives e.g. Wikidata or [GS1](https://ref.gs1.org/voc/) have defined many other terms that can be mixed in alongside those we define at Schema.org. We also make efforts to align our designs to relevant external standards and initiatives, even when it reduces the global elegance of Schema.org considered alone. For example in a bibliographic or cultural heritage context, we may be influenced by initiatives like MARC, BibFrame, and FRBR, while for e-commerce, we collaborated with [Good Relations](https://blog-Schema.org/2012/11/08/good-relations-and-schema-org/) and GS1. Schema.org's [news](https://schema.org/docs/news.html)-related terms were heavily influenced by incorporating [IPTC's rNews](https://iptc.org/standards/rnews/) design, alongside collaborations with [fact checkers](https://www.poynter.org/product-category/fact-checking/), the [Trust Project](https://thetrustproject.org/), and others. Our TV and Music related vocabularies are heavily influenced by working with the [BBC and the European Broadcasting Union](https://www.bbc.co.uk/ontologies), alongside [the Music ontology](http://musicontology.com/docs/getting-started.html) and [MusicBrainz](https://musicbrainz.org/doc/LinkedBrainz/RDF); our schemas reflect these prior designs. We prefer to collaborate in this way, improving Schema.org incrementally and working to polish, integrate and blend such designs rather than produce our own pure model in isolation. The result may lack global elegance but brings our work into alignment with related efforts worldwide.

We always welcome issues that track usability and readability issues, but encourage a focus on concrete situations (e.g. how to describe repeating events) rather than global philosophical concerns (e.g. whether a `Reservation` or `Action` is "really" an `Event`). We prioritize local coherence (having sensible ways to describe many common situations) over global elegance (having a global theory in which everything has a sensible place). This doesn't mean we never have cleanups, but they are balanced against (and often outweighed by) other considerations.

When we add terms, often into the "Pending" area, we strongly encourage feedback that takes a global perspective: how does a new term relate to others, how could it be used alongside pre-existing patterns, etc. The changes we make during this integration phase reflect such considerations, but are usually expressed through modest rewording, examples, or adjustments to the documentation of type/property links, rather than through major restructuring.

- Suggestions for improvements are always welcome here - please search for older discussions (including closed issues) before opening a new issue.
- We particularly value improvements to existing definitions, examples and text, to clarify how Schema.org vocabulary is used in practice.
- Please don't be surprised or offended if you raise an issue proposing new schemas and it is marked by the project team as "[noted](https://github.com/schemaorg/schemaorg/issues?q=is%3Aissue+label%3A%22Closed+and+Noted+%28and+possibly+Queued%29%22+is%3Aclosed)" then closed. We have 100s of issues discussing possible improvements, and to keep things manageable we adopt the convention of noting then closing issues that are not likely to be immediately explored.
- While many Schema.org improvements have been proposed via Github's "[Pull request](https://help.github.com/articles/about-pull-requests/)" mechanism (see also our list of [PRs](https://github.com/schemaorg/schemaorg/pulls)), please do not undertake any substantial development work without agreeing it with the project team here first.
- All Pull Requests should reference specific issues that they're fixes or solutions for. This lets the Schema.org community discuss problems and topics without it being tied too closely to a specific (and easily outdated) proposed fix.
- Please note that some changes are much easier to make than others: the wording/phrasing in definitions is relatively easy to amend, whereas the exact spelling of a type or property ('Person', 'startDate' etc.) is much more disruptive to change.
- There are many other projects developing schemas and ontologies for the Web, e.g. [Wikidata](http://wikidata.org/) or the vocabulary projects in the [Linked Data](https://lov.linkeddata.es/dataset/lov/) community. Many of these projects go into more expressive detail than is possible for a project like Schema.org. To keep Schema.org manageable, we have a strong bias towards designs that are grounded in large scale usage on the Web, in particular [usage](https://github.com/schemaorg/schemaorg/issues/652) by data-consuming applications since these in turn motivate data publishers. Other schema initiatives have different priorities and make different tradeoffs.

See more on ["How we work"](https://schema.org/docs/howwework.html)

# Software

For most collaborators, all you need to know about the software is how to run it.

The objective of the software is to create a static copy of the Schema.org site, including potential local changes, to inspect and run behind a simple web server on a local system for testing. In the same way that a production release is deployed to a cloud server, your local version could then be deployed to a virtual machine using gcloud to enable collaboration with others.

Full instructions are available in [SOFTWARE_README.md](software/SOFTWARE_README.md) explaining how to create the initial local copy to work with, then evolve to test out any changes.

Essentially you will need to have a Linux-like (inc Mac) environment loaded with Python version 3.11 or above. You can then make test builds of Schema.org running on your own machine accessible as http://localhost:8080/ or else post them on appspot.com for collaboration. See the [Appengine documentation](https://cloud.google.com/appengine/docs) for details of the relevant gcloud commands.

If you work primarily on Windows, use the Windows Subsystem for Linux (WSL2) or another POSIX-like environment to follow these commands. WSL2 provides the required tooling (Python, make, git) and matches the paths referenced in [SOFTWARE_README.md](software/SOFTWARE_README.md), avoiding discrepancies between Windows native shells and the scripts in this repository.

More detailed information about the software is available in [SOFTWARE_README.md](software/SOFTWARE_README.md).

See also notes in the wiki: https://github.com/schemaorg/schemaorg/wiki/Contributing

# Formats and standards

All schemas and examples are in data/ in utf-8 encoded files.

The main schemas file is data/schema.ttl (utf-8)

While developing schemas, using data/sdo-somethinghere-schema.ttl can be useful.

The format is based on W3C RDFS in RDF/Turtle format.

The examples are stored in data/examples.txt (utf-8) and other \*.txt files.

As with schemas, data/\*examples.txt will also be read. It can be useful to develop
using separate files. When vocabulary is finally integrated into the main repository, schema
data will be merged into Schema.org. However, examples will stay in separate files, as this
works better with git's file comparison machinery.

The data/releases/ hierarchy is reserved for release snapshots (see https://schema.org/version/).

The ext/\*/ hierarchy is reserved for extensions (see https://schema.org/docs/extension.html).

We no longer use Github branches for work-in-progress. The main/ branch is our latest candidate. It is not guaranteed to be in a conceptually consistent state, but should stabilize prior to circulation of a release candidate for review.

# Notes

This documentation concerns the software codebase rather than Schema.org itself.

However, do note that labels, comments, and documentation should use US English (in the code
and schemas). If a choice between English variants is needed, aim for international
English wherever possible.
