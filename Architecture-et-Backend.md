# Architecture 


![Schémas architecture](https://cdn.discordapp.com/attachments/895621431612805150/1083029676047487116/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3935343431323032313136323539383431302f3935373633343739303138343539353530372f756e6b6e6f776e2e706e67.png)

Notre architecture consiste en deux choses : un backend et un frontend.

Le frontend est le côté client du site web. Il est le vitrine du site web dans lequel l'utilisateur peut interagir aux éléments du site. Le frontend est composé de HTML, CSS, et Javascript, et son but est de prendre l'info des utilisateurs. Lorsqu'il reçoit des données de l'utilisateur, il envoi ces données sur la forme des requêtes aubackend.

Le backend est le côté serveur du site web. Il n'est pas accessible aux utilisateurs, car il héberge et gère les informations qu'il reçoit. La partie API gère les requêtes HTTP appelées par l'user - qui demandent à récupérer des données spécifiques au système fichier (HTML, CSS, ou des images) ou la base des données. Ces requêtes peuvent être autorisées ou pas, et le backend enverra une réponse au frontend, qui l'affiche à l'utilisateur.


# Backend

**Node.js**

Node.js est un server-side framework mise en place au Javascript Engine de Google Chrome. Développé par Ryan Dahl en 2009, il a été créé pour le développement rapide et évolutif des applications web. Il utilise une architecture I/O orienté aux événements, adapté pour les applications web qui consomment beaucoup de données. Écrit en Javascript, il peut être lancé sur Windows, Mac OS X, et Linux, et il a une bibliothèque extensive des modules qui simplifie le développement. Le client demande que le backend soit du node JS afin de pouvoir effectuer la maintenance lui même. 

1. Justification du choix 

Nous avons analysé quatres outils backend possible à implémenter dans notre projet: Django, Ruby on Rails, Laravel, et Node.js.

Django porte une documentation détaillé qui facilite l'apprentissage, et permet de collaborer avec une variété des bases des données relationnels. Cependant, il est monolithique et difficile à implementer, et il n'est pas adapté pour la création d'un API - un besoin pour notre projet. Ruby on Rails utilise une autre langue (Ruby) qui nécessite une periode d'apprentissage, même s'il est excellent pour les grosses applications. En plus, sa documentation limitée empêche son débuggage par les développeurs. Laravel est une framework open-source fondé sur PHP, portant une documentation extensive. Il est évolutif et fléxible grâce à son architecture MVC, modulable, et son logic est facilement intégré dans le site web. Mais, il manque des outils natifs, qui nécessite l'intégration des outils third-party pour la customisation. En plus, il faut une certaine maîtrise sur PHP pour bien implémenter la technologie.

Dans ce cas, nous avons choisi Node.js pour tels raisons. Premièrement, la technologie est très répandu, et porte une documentation qui adapte et évolue. Deuxièmement, Node est adapté pour la création d'un API et la gestion responsive des requêtes. Il est performant pour des sites web qui n'utilisent pas trop de memoire. FInalement, il est fléxible et customisable grâce à un gestionnaire des packages (npm). De plus, c'est une demande client. Néanmoins, nous avons fait ce comparatif comme si le client n'avais pas obliger Node JS

| Technologie    | Laravel [1]                                                                                                                                                     | Node.js [1]                                                                                                                                                                                           | Ruby on Rails                                                               | Django [6]                                                                                                       |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| Langage        | PHP                                                                                                                                                         | Javascript                                                                                                                                                                                            | Ruby                                                                        | Python                                                                                                           |
| Architecture   | MVC [6]                                                                                                                                                        | Orienté événement [6]                                                                                                                                                                                 | MVC [5][8]                                                                  | MVT [6]                                                                                                          |
| Avantages      | - simple - documentation extensive car open-source - évolutif - fléxible à cause d'architecture MVC - modulable - intégration facile de logic dans le site web | - haute performance - customisation extensive grâce au gestionnaire de package (npm) - support exhaustive avec les librairies - excellent pour la création de l'API - gestion responsive des requêtes | - Efficace - Développement rapide - Excellent pour les grosses applications | - Facile à apprendre - Collaboration avec des bases des données relationnels - Évolutif - Documentation détaillé |
| Inconveniences | - manque des outils intégrés - besoin d'importation des outils third-party pour customiser le site web                                                         | - programmation asynchrone - un seul thread, incompatibles avec des outils qui ont besoin des CPU intensives                                                                                                                    | - Pas assez de documentation - Lente [8] - Pas trés évolutif                 | - Monolithique - Ne pas performant avec des petites applications - Difficile à implémenter                       |

2. Organisation du code
```
Dev-Web-2023/
├─ backend/
│  ├─ index.js
|  ├─ helpers/
|  |  ├─ database.js
|  |  ├─ ...
|  ├─ routes/
|  |  ├─ user.js
|  |  ├─ ...
├─ frontend/
│  ├─ src/
│  │  ├─ index.css
│  │  ├─ index.js
│  ├─ public/
│  │  ├─ favicon.ico
│  │  ├─ index.html
├─ node_modules/
├─ package.json
```
### Explication
* Le dossier `node_modules` contient tous les modules que nous utilisons dans Node.js.
* Le fichier `package.json` permet de référencer le nom, la version, ainsi qu'une description du projet. Il permet également de créer des scripts que l'on peut ensuite appeler via la commande "npm" mais aussi de lister tout les packages installer dans NodeJS.
* Le dossier `backend` qui sert à contenir les fichiers backend du site web. Il contient le fichier `index.js` qui sert à démarrer le server web grâce au module Express et ce via la commande "node backend/index.js". 
* Le dossier `routes` situé dans le dossier `backend` qui sert à contenir les fichiers backend qui gére les differents routes de l'API.
* Le dossier `helpers` situé dans le dossier `backend` qui sert à contenir les fichiers de configurations pour certains modules externes comme la base des données.
* Finalement, nous retrouvons un dossier `frontend` qui contient lui-même deux sous-dossier, le premier appeler `src` qui stock tout les fichiers Javascript et CSS que nous avons besoin pour le site web et le second appeler `public` qui lui stock toutes les images et icons.

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# Base de données 

**MariaDB**

1. Justification du choix 

Pour notre base de données, nous avons comparé quatres logiciels populaires: MariaDB, MongoDB, MySQL, et PostgreSQL. 

MongoDB est une base de données non-relationnel qui appartient sur le stack MEAN. Basé sur Javascript, il est simple à implémenter et à utiliser grâce à son syntax. Aussi, il est évolutif à cause de la partition shard pour une évolution "horizontale". Cependant, il n'est pas adapté pour la transaction des données, et n'est pas compatible avec SQL. MySQL est une base de données rélationnel open-source comme MariaDB et PostgreSQL, et il est très répandu. Il est utilisé pour le développement rapide d'une DB et il est très sécurisé. Mais, il faut une license payante pour avoir les meilleurs fonctionnalités.

MariaDB et PostgreSQL, comme mentionné en haut, sont open-source, donc leurs logiciels sont gratuits et ont des supports extensifs. Ils portent chacun leurs mérits: PostgreSQL supporte les types JSON et JSONB pour les données et est performant grâce à líndexation partielle. MariaDB est plus léger que PostgreSQL, et offre une meilleur execution des requêtes. Finalement, nous avons choisi MariaDB car il est plus adapté pour la DB que nous avons besoin. En plus, sa documentation est plus accessible que PostgreSQL, qui l'en offre qu'en anglais. Aussi, il est plus facile d'implementer et maintenir une instance de MariaDB.

| Technologie   | MariaDB                                                                                                                                                                                                         | MongoDB                                                                                                                                                                                  | MySQL [17]                                                                                                                                                                            | PostgreSQL [18]                                                                                                                                                                                                 |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Modèle        | Rélationel                                                                                                                                                                                                      | Non-rélationel / document store                                                                                                                                                          | Rélationel                                                                                                                                                                            | Object-relational                                                                                                                                                                                               |
| Avantages     | - haute performance - sécurité - facile à utiliser - support XML - license GPL/BSD, donc gratuit - meilleur execution des requêtes | - partition Shard pour l'organization des documents - basé sur Javascript - response plus réactif car orienté au document - simple - évolutif - gestion des données grâce à "map reduce" | - simple à implémenter - évolutif et fléxible - open-source et gratuit - développement rapide - haute sécurité                                                                        | - fiable - intégrité des données - multiprocessus - plusieurs modes de cryptage - supporte le type JSON pour les données - mises à jour de sécurité régulières - plus performant grâce à l'indexation partielle |
| Inconvenients | - moteur assez nouveau, pas de garantie pour les améliorations - besoin d'abonnement pour plus de support techniques - ne pas totalement compatible avec SQL                                                    | - incompatible avec SQL - pas de gestion de cache - non adapté pour le transaction des données                                                                                           | - non adapté pour les modèles plus complex - susceptible à la corruption des données - manque d'outils fiables pour le debugging - beaucoup de restraints à cause d'entreprise Oracle | - documentation extensive seulement en anglais - basse performance pour lire les données - pas disponible au tous les hôtes par défaut - difficile à implémenter                                                |  



 Maria DB est une solution gratuite commercialement comme ce projet à pour but d'être un projet commercial, nous avons opté pour ce choix 
Le client a déja de l'expérience avec Maria DB (son projet d'intégration) et pousse vers ce choix afin de pouvoir assurer la maintenance lui même. Afin de réduire un maximum, les couts de maintenance. 
2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]
