# Description, intérêt et objectif
  
L'objectif principal de cette fonctionnalité est de permettre à un client ou à un membre de retirer de son panier un article qu'il ne souhaite plus acheter. Cette action peut être représentée de différentes manières, mais il s'agira dans la plupart des cas d'un bouton. Une fois cette action effectuée, l'article doit disparaître du panier et ne plus être visible sur la page.

# Critères d'acceptation  

- Tout utilisateur du site doit pouvoir accéder à la page du panier.
- S'il n'y a pas d'articles dans le panier, la section "panier" de la page ne doit rien afficher.
- Tout utilisateur du site doit pouvoir retirer un article de son panier.
- Si l'article n'existe plus pendant que vous le retirez du panier, un message doit apparaître pour vous en informer.
- Une fois qu'un article est retiré du panier, il ne doit plus être visible dans la liste des articles.

## Validations fonctionnelles spécifiques à la US   

- Je dois avoir des articles dans mon panier en visitant d'abord la page de la boutique et en sélectionnant les articles que je veux. J'accède ensuite à la page du panier.
- Comme je suis maintenant dans le panier, je devrais pouvoir voir les articles que j'ai sélectionnés dans la boutique.
- En tant que visiteur du site, je dois cliquer sur l'icône du panier dans la navigation pour accéder à la liste des articles ajoutés au panier.
- Considérant que je suis maintenant dans la page du panier, je devrais pouvoir cliquer sur un bouton pour retirer l'article choisi de mon panier.
- Etant donné que je suis maintenant dans la page du panier, je devrais pouvoir voir la liste des articles sans le produit retiré.

## Validations génériques  

* Les éléments utiliser pour l'US ont un code coverage de minimum 70% 
* L'US est couverte par des testes unitaire [] L'US est responsive pour les téléphone et tablette 
* La review du code a été faite par un autre membre de l'équipe 

# Apparence / Layout  

## Emplacement 

Pour accéder à cette fonction, je dois me rendre sur la page du panier du site web, que je sois connecté ou non. Une fois sur la page du panier, je dois voir une liste d'articles, chacun avec un bouton à l'intérieur ou à côté de l'article que je souhaite retirer de mon panier.

## Maquettes  

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]  

# Dépendances techniques  

## Prérequis  

- La base de données et le système d'enregistrement devraient déjà être mis en œuvre.
- Le backend/API doit être mis en œuvre avec un route "panier".
- La page de la boutique devrait déjà être disponible.
- La page du panier doit déjà être mise en place.

## Utilisation de l'API  

- Le route "/products" pour l'accès aux articles sur la page de vente

## Librairies  

[Librairies nécessaires pour l'implémentation de la US]  

## Impact sur la DB  

En soi, cette fonctionnalité n'aura pas d'impact direct sur la base de données, puisque nous ne faisons qu'afficher les articles du panier sur une nouvelle page.

# Découpage en tâches  

- Ajoutez un bouton avec une désignation `remove` ou `delete` à chaque élément de la liste du panier.
- Écrire une logique sur ces boutons qui supprimera l'élément choisi du `localStorage` ou du `sessionStorage`.
- Écrire une logique qui rafraîchira la liste des éléments de `localStorage` ou de `sessionStorage` dans la section du panier.

Estimation du temps de réalisation: 4 heures