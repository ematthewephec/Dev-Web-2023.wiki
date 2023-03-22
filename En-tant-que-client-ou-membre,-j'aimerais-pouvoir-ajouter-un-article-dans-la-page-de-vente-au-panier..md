# Description, intérêt et objectif  

Lorsqu'un client ou un membre consulte la page de la boutique, il vérifie les détails des articles disponibles à l'achat. Lorsqu'il décide d'acheter un produit, il doit pouvoir l'ajouter à son panier. Cette action est généralement représentée par un bouton, mais il peut y avoir d'autres façons d'ajouter un article au panier du client ou du membre. L'objectif principal de cette tâche est de stocker temporairement les articles souhaités avant de les acheter.

# Critères d'acceptation

- Tout utilisateur du site doit pouvoir consulter les articles qu'il souhaite acheter.
- Tout utilisateur du site doit pouvoir ajouter un article à son panier.
- Si un article n'est plus disponible lorsqu'un utilisateur tente de l'ajouter à son panier, un message doit l'en avertir.
- Tout utilisateur du site doit pouvoir voir un aperçu du panier sans y accéder.

## Validations fonctionnelles spécifiques à la US  
- En tant que visiteur du site, je dois cliquer sur l'onglet `Products/Shop` dans la navigation pour accéder à la liste des articles vendus sur le site.
- Étant donné que je me trouve sur la page de la boutique, je devrais pouvoir cliquer sur un bouton pour ajouter l'article à mon panier.
- Étant donné que je me trouve sur la page de la boutique, je dois pouvoir voir l'article dans la vue d'ensemble du panier.

## Validations génériques  

* Les éléments utilisées pour l'US ont un code coverage de minimum 70% 
* L'US est couverte par des testes unitaires 
* L'US est responsive pour les téléphone et tablette 
* La review du code a été faite par un autre membre de l'équipe 

# Apparence / Layout  

## Emplacement 

Pour accéder à cette fonctionnalité, je dois me rendre sur la page de la boutique du site web, que je sois connecté ou non. Une fois sur la page de la boutique, je dois voir un bouton à l'intérieur ou à côté de l'article que je souhaite ajouter à mon panier.

## Maquettes  

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]  

# Dépendances techniques  

## Prérequis  

- La base de données avec une table "produits" devrait déjà être implémentée.
- Le backend/API doit être implémenté avec une route `/products`.
- La page de la boutique doit déjà être mise en place et doit être accessible à tous.
- Les articles doivent déjà être listés sur la page de la boutique.

## Utilisation de l'API  

- Le route `/products` pour l'accès aux articles sur la page de vente

## Librairies  

[Librairies nécessaires pour l'implémentation de la US]  

## Impact sur la DB  

L'impact sur la base de données est minime, puisqu'il suffit de charger tous les articles stockés dans la table `Products`. 

# Découpage en tâches  
- Ajouter un bouton avec une désignation `add` au module `product` dans React
- Écrire la logique dans le bouton `add` qui ajoute le produit au `localStorage` ou au `sessionStorage`.
- Afficher la liste dans `localStorage` ou `sessionStorage` dans une fenêtre dropdown ou pop-up 

+ Estimation du temps de réalisation: 4 heures