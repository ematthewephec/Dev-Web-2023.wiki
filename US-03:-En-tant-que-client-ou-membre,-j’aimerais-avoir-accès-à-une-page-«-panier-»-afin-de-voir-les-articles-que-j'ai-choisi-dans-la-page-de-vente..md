# Description, intérêt et objectif  

En choisissant d'acheter un nouveau produit ou un abonnement, le client ou le membre aura accès à une page de panier contenant une liste d'articles qu'il souhaite acheter. Cette liste d'articles choisis provient de la page du magasin où le client ou le membre a sélectionné les articles potentiels qu'il souhaitait avoir. [US 02]

# Critères d'acceptation  

- Un visiteur ne doit pas avoir accès à cette page avant de s'être enregistré sur le site.
- Un client enregistré qui n'a pas mis d'articles dans son panier verra une liste vide lorsqu'il accède à cette page.
- Lorsqu'un client enregistré a sélectionné et placé des articles dans son panier, il peut voir ces articles dans une liste.

## Validations fonctionnelles spécifiques à la US   

- En tant que visiteur du site, je dois cliquer sur l'onglet "login" dans la navigation et entrer mes données d'identification valides dans les champs de saisie. Ensuite, je clique sur le bouton de connexion.
- Une fois connecté, je dois avoir des articles dans mon panier en visitant d'abord la page de la boutique et en sélectionnant les articles que je veux. J'accède ensuite à la page du panier.
- Comme je suis maintenant dans le panier, je devrais pouvoir voir les articles que j'ai sélectionnés dans la boutique.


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
![Mockup](https://cdn.discordapp.com/attachments/913185675073970249/1088391612180221982/image.png)

# Dépendances techniques  

## Prérequis  

- La base de données devraient déjà être mis en œuvre.
- Le backend/API doit être mis en œuvre avec un route `/products`.
- Les articles sélectionnés dans la boutique doivent être stockés dans une liste temporaire à laquelle le panier peut accéder.

## Utilisation de l'API  

- Le route `/products` pour l'accès aux articles sur la page de vente

## Librairies  

[Librairies nécessaires pour l'implémentation de la US]  

## Impact sur la DB  

En soi, cette fonctionnalité n'aura pas d'impact direct sur la base de données, puisque nous ne faisons qu'afficher les articles du panier sur une nouvelle page.

# Découpage en tâches  

- Ajouter un nouveau module `basket` dans React
- Ajouter le nouveau module au routage de l'application React
- Ajouter une section dans la page qui contiendra la liste des articles du panier
- Écrire la logique qui affichera la liste des articles depuis `localStorage` ou `sessionStorage` dans la section ajoutée.

Estimation du temps de réalisation: 4 heures