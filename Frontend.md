
# Frontend 

Dans le cadre de la réalisation de ce projet, nous avons opté pour developper le frontend de l'application web en **REACT**

1. Justification du choix du framework JS<br>
Un **framework** est une collection de plusieurs librairies, une architecture minimale de projet et un ensemble de scripts pour vous simplifier le développement.
Un **framework JavaScript** est une bibliothèque de fonctions pré-écrites en JavaScript facilitant le développement d'applications fondées sur JavaScript.
Il existe plusieurs framework Js parmi lesquels nous avons les plus utilisés React, Angular, Vue

[**React**](https://fr.wikipedia.org/wiki/React) est une bibliothèque JavaScript libre développée par Facebook depuis 2013. Son but principal détant de faciliter la création d'application web monopage, via la création de composants dépendant d'un état et générant une page HTML à chaque changement d'état. 
Nous avons opter <br><br>
[**Angular**](https://fr.wikipedia.org/wiki/Angular) est un framework pour clients, open source, basé sur TypeScript et codirigé par l'équipe du projet « Angular » chez Google ainsi que par une communauté de particuliers et de sociétés.

[**Vuejs**](https://fr.wikipedia.org/wiki/Vue.js), est un framework JavaScript open-source utilisé pour construire des interfaces utilisateur et des applications web monopages. 

### Comparatif

<html>
<body>
<!--StartFragment-->

Caractéristiques | React | Angular | Vue
-- | -- | -- | --
Langage | JavaScript | TypeScript | JavaScript
Courbe d'apprentissage | Raide | Raide | Doux
Virtual DOM | Oui | Oui | Oui
Performances | Très bonnes | Moyennes | Très bonnes
Composants | Réutilisables | Réutilisables | Réutilisables
Documentation | Bien documenté | Bien documenté | Bien documenté
Taille|petit| Grand|petit
Nombre de bibliothèques tierces|60000+|5000+|18000+
Taille de la communauté|Très grande|Grande|Grande
Nombre de projet open source|40000+|5000+|12000+
<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

Au vu du tableau comparatif présenté ci haut, nous pouvons constater que ces frameworks ont pour la plus par les même utilité cependant pour la réalisation de ce projet, nous avons opté pour le framework **React**.
Le client n'ayant pas spécifié les technologies à utiliser, nous prenons React du fait que nous avons des connaissances de base ce qui est un plus lors de l'apprentissage du framework.
De plus, de part sa forte communauté de developpeur active, de ses nombreux projets open source, et de sa documentation très fournie, il sera plus simple pour nous de vite trouver des solution en cas de problème.

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

[**Bootstrap**](https://www.eprojet.fr/cours/bootstrap/01-bootstrap-framework-bootstrap#:~:text=Bootstrap%20est%20un%20framework%20CSS,d%C3%A9j%C3%A0%20%C3%A9t%C3%A9%20pens%C3%A9%20pour%20vous.) est un framework CSS permettant de faciliter l'écriture de la mise en forme CSS d'un site web.Nous optons pour ce choix pour les raisons suivantes:

* Responsive : On obtient un site web responsive de base, ce qui n'est pas négligeable, cela est même indispensable de nos jours avec les smartphones et tablette 

* site web jolie : Il existe plusieurs thèmes préfaits de haute qualité et une multitude de classes css que l'on peut utiliser 

* Un gain de temps : Nous ne nous occupons quasiment plus que d'écrire le code Html et d'appeler des classes CSS pré-existantes. Il devient très rapide de monter la mise en forme d'une page web.

Compatibilité : A priori, la présentation visuelle sera la même sur tous les navigateurs.

Graphisme : Lorsqu'on développe en programmation, cela nous permet d'avoir une apparence de site sans écrire une seule ligne de CSS (à l'origine, bootstrap a justement été créé pour simplifier le travail de présentation visuelle aux développeurs côté back). Cela est une aubaine pour les développeurs qui préfèrent la partie fonctionnelle à la partie graphique

3. Organisation du code

![Architecture des fichiers react](https://github.com/ematthewephec/Dev-Web-2023/blob/main/architecture%20react.png)<br>

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement
* Le frontend React envoie une requête HTTP à l'API du backend en utilisant la bibliothèque fetch ou axios, ou toute autre bibliothèque similaire.

* L'API du backend traite la requête et renvoie les données en réponse au frontend. Les données peuvent être au format JSON ou tout autre format.

* Le frontend React utilise les données reçues pour mettre à jour l'état de ses composants et afficher les informations dans l'interface utilisateur.

* Si l'utilisateur interagit avec l'interface utilisateur, par exemple en remplissant un formulaire ou en cliquant sur un bouton, le frontend React envoie une nouvelle requête au backend pour mettre à jour les données côté serveur.

* Le backend traite la nouvelle requête et renvoie les données mises à jour en réponse.

* Le frontend React met à jour l'état de ses composants et affiche les nouvelles informations dans l'interface utilisateur.
### Exemple

Avec React, on réalise l'interface utilisateur et nous prendrons dans ce cas la page de connexion.
* Lorsqu'un utilisateur est sur la page de connexion, il remplie le formulaire avec ses identifians; ces derniers seront envoyés  à l'API sous forme de requête HTTP, une fois l'API les reçoient les trasmet au backend qui sait comment traité ces informations selon qu'elles sont correctes ou pas.
* Une fois le backend traite ces informations, il les renvoient souvent au format JSON et selon si les informations ont été correct ou pas, le frontend affichera la page d'accueil ou alors une page "404 NOT FOUND" ou encore affichera tout simplement un message d'érreur permettant à l'utilisateur de savoir où se trouve l'erreur.