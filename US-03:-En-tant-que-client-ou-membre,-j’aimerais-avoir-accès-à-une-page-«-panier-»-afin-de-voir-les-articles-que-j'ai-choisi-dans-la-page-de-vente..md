# Description, intérêt et objectif  

En choisissant d'acheter un nouveau produit ou un abonnement, le client ou le membre aura accès à une page de panier contenant une liste d'articles qu'il souhaite acheter. Cette liste d'articles choisis provient de la page du magasin où le client ou le membre a sélectionné les articles potentiels qu'il souhaitait avoir. [US 02]

# Critères d'acceptation  

- Un visiteur ne doit pas avoir accès à cette page avant de s'être enregistré sur le site.
- Un client enregistré qui n'a pas mis d'articles dans son panier verra une liste vide lorsqu'il accède à cette page.
- Lorsqu'un client enregistré a sélectionné et placé des articles dans son panier, il peut voir ces articles dans une liste.

## Validations fonctionnelles spécifiques à la US   

- En tant que visiteur du site, je dois cliquer sur l'onglet "login" dans la navigation et entrer mes données d'identification valides dans les champs de saisie. Ensuite, je clique sur le bouton de connexion.
- Une fois connecté, je dois avoir des articles dans mon panier en visitant d'abord la page de la boutique et en sélectionnant les articles que je veux. J'accède ensuite à la page du panier.
- Comme je suis maintenant dans le panier, je devrais pouvoir voir les articles que j'ai sélectionnés dans la boutique. Les articles dans le panier doivent être montré dans ce format: nom du produit, la quantité, et le subtotal du produit avec deux chiffres decimales.
- En accedant le panier, si je n'ai rien ajouté dans mon panier depuis la boutique, je dois voir un message qui m'informe que le panier est vide.
- En accedant le panier, si un article a été ajouté dans le panier, mais il ne correspond pas à la base des données, je ne peux pas le voir dans la liste.

## Validations génériques  

* Les éléments utiliser pour l'US ont un code coverage de minimum 70% 
* L'US est couverte par des testes unitaire [] L'US est responsive pour les téléphone et tablette 
* La review du code a été faite par un autre membre de l'équipe 

# Apparence / Layout  

## Emplacement 

- En tant que visiteur du site, je dois cliquer sur l'onglet "login" dans la navigation et entrer mes données d'identification valides dans les champs de données. Ensuite, je clique sur le bouton de connexion.
- Une fois connecté, je dois avoir des articles dans mon panier en visitant d'abord la page de la boutique et en sélectionnant les articles que je veux. J'accède ensuite à la page du panier.

## Maquettes  

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

Pour acceder la page panier:

![Access Mockup](https://cdn.discordapp.com/attachments/1100763066557284353/1100815038014574592/image.png)  

Un panier vide:

![Empty Basket Mockup](https://cdn.discordapp.com/attachments/1100763066557284353/1100815805400223846/image.png)

Un panier rempli:

![Basket Mockup](https://cdn.discordapp.com/attachments/1100763066557284353/1100816217155055646/image.png)

# Dépendances techniques  

## Prérequis  

- La base de données devraient déjà être mis en œuvre.
- Le backend/API doit être mis en œuvre avec un route `/products`.
- Les articles sélectionnés dans la boutique doivent être stockés dans une table `Baskets` dans la base de données.

## Utilisation de l'API  

- Le route `/products` pour l'accès aux articles sur la page de vente
- Le route `/baskets/:userId` afin d'accèder le panier du client ou membre 

## Librairies  

- Axios dans React pour l'appel de backend à partir du frontend
- Dotenv dans Node.js pour accèder les variables d'environnement dans 

## Impact sur la DB  

En soi, cette fonctionnalité possède d'impact direct sur la base de données, puisque nous l'appelons pour prendre le panier du client et afficher les articles du panier sur une nouvelle page.

# Découpage en tâches  

- [x] Ajouter un nouveau module `basket` dans React
- [x] Ajouter le nouveau module au routage de l'application React
- [x] Ajouter une section dans la page qui contiendra la liste des articles du panier
- [x] Écrire la logique qui affichera la liste des articles depuis la base des données dans la section ajoutée.
- [] Écrire des tests unitaires pour couvrir tous les cas de validation.

Estimation du temps de réalisation: 4 heures