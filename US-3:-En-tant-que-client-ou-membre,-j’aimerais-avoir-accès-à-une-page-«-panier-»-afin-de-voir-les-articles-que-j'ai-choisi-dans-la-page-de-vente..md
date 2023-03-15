# Description, intérêt et objectif  

En choisissant d'acheter un nouveau produit ou un abonnement, le client ou le membre aura accès à une page de panier contenant une liste d'articles qu'il souhaite acheter. Cette liste d'articles choisis provient de la page du magasin où le client ou le membre a sélectionné les articles potentiels qu'il souhaitait avoir.  

# Critères d'acceptation  

- Un visiteur ne doit pas avoir accès à cette page avant de s'être enregistré sur le site.
- Un client enregistré qui n'a pas mis d'articles dans son panier verra une liste vide lorsqu'il accède à cette page.
- Lorsqu'un client enregistré a sélectionné et placé des articles dans son panier, il peut voir ces articles dans une liste.

## Validations fonctionnelles spécifiques à la US  
[Par exemple :  

* Lorsque l'utilisateur non connecté clique sur le bouton "s'enregistrer" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de création de compte/profil.    
* Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire :      
	- Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil     
	- Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.   ]  

## Validations génériques  

[Les critères choisis par votre équipe et applicables à toutes vos US.   

Par ex :  

* La US est couverte par plusieurs tests unitaires, et tous les tests passent 
* Le taux de couverture de test de la US est de min XX % 
* Le client a testé lui-même la US et l'a validée 
* Au moins un autre développeur a fait une "review de code" 
* Le code de la US est déployé sur la branche production 
* La documentation de la US est réalisée 
* ... ]   

# Apparence / Layout  

## Emplacement 

- En tant que visiteur du site, je dois cliquer sur l'onglet "login" dans la navigation et entrer mes données d'identification valides dans les champs de données. Ensuite, je clique sur le bouton de connexion.
- Une fois connecté, je dois avoir des articles dans mon panier en visitant d'abord la page de la boutique et en sélectionnant les articles que je veux. J'accède ensuite à la page du panier.

## Maquettes  

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]  

# Dépendances techniques  

## Prérequis  

- La base de données et le système d'enregistrement devraient déjà être mis en œuvre.
- Le backend/API doit être mis en œuvre avec un route "panier".
- Les articles sélectionnés dans la boutique doivent être stockés dans une liste temporaire à laquelle le panier peut accéder.

## Utilisation de l'API  

- Le route "/products" pour l'accès aux articles sur la page de vente

## Librairies  

[Librairies nécessaires pour l'implémentation de la US]  

## Impact sur la DB  

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]  

# Découpage en tâches  
- Tâche 1 
- Tâche 2 
...   

+ Estimation du temps de réalisation: 4 heures