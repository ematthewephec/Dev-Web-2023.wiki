# Architecture 


![Schémas architecture](https://cdn.discordapp.com/attachments/895621431612805150/1083029676047487116/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3935343431323032313136323539383431302f3935373633343739303138343539353530372f756e6b6e6f776e2e706e67.png)

Notre architecture consiste en deux choses : un backend et un frontend.

Le frontend est le côté client du site web. Il est le vitrine du site web dans lequel l'utilisateur peut interagir aux éléments du site. Le frontend est composé de HTML, CSS, et Javascript, et son but est de prendre l'info des utilisateurs. Lorsqu'il reçoit des données de l'utilisateur, il envoi ces données sur la forme des requêtes aubackend.

Le backend est le côté serveur du site web. Il n'est pas accessible aux utilisateurs, car il héberge et gère les informations qu'il reçoit. La partie API gère les requêtes HTTP appelées par l'user - qui demandent à récupérer des données spécifiques au système fichier (HTML, CSS, ou des images) ou la base des données. Ces requêtes peuvent être autorisées ou pas, et le backend enverra une réponse au frontend, qui l'affiche à l'utilisateur.


# Backend

**[Technologie choisie]**

1. Justification du choix 

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial.  

Exemples de ce qu'il ne faut pas faire : 
"Nous avons choisi Django" 
- "parce que nous avons fait du Python en Q1 "
- "parce que nous avions envie d'apprendre cette technologique "
- "parce que c'est une technologie très utilisée sur Internet ]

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
* Le dossier `backend` qui sert à contenir les fichiers backend du site web. Il contient le fichier `server.js` qui sert à démarrer le server web grâce au module Express et ce via la commande "node backend/index.js". 
* Finalement, nous retrouvons un dossier `frontend` qui contient lui-même deux sous-dossier, le premier appeler `src` qui stock tout les fichiers Javascript et CSS que nous avons besoin pour le site web et le second appeler `public` qui lui stock toutes les images et icons.


3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# Base de données 

[Technologie choisie]

1. Justification du choix 

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]
