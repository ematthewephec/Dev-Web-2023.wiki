# Description, intérêt et objectif  

Un utilisateur arrivant sur le site qu'il soit connecter ou non, doit pouvoir avoir accès à une pages sur laquelle il pourra retrouver une liste avec tous les articles qui sont disponibles à la vente ou à l'abonnement sur le site. Les articles seront présentés l'un après l'autre avec une image représentative et un petit texte résumant le produit. 

# Critères d'acceptation  

- Un visiteur non connecter peu avoir accès à la liste des articles
- En cas d'absence d'article, un message s'affiche 
- L'affichage ce fait comme souhaité avec un ou plusieurs articles

## Validations fonctionnelles spécifiques à la US  
[Par exemple :  

* Lorsque l'utilisateur non connecté clique sur le bouton "s'enregistrer" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de création de compte/profil.    
* Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire :      
	- Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil     
	- Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.   ]  

## Validations génériques  

- [ ] Les éléments utiliser pour l'US ont un code coverage de minimum 70%   
- [ ] L'US est couverte par des testes unitaire    
- [ ] L'US est responsive pour les téléphone et tablette   
- [ ] La review du code a été faite par un autre membre de l'équipe    

# Apparence / Layout  

## Emplacement 

[Expliquer comment atteindre cette fonctionnalité en termes de navigation, de connexion, ...]  

## Maquettes  

![image](https://user-images.githubusercontent.com/71373028/226135032-0ea29ee2-014a-49e3-93ba-106421a01b8f.png)

# Dépendances techniques  

## Prérequis  

[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]  

## Utilisation de l'API  

[Liste des endpoints de l'API utilisés]  

## Librairies  

[Librairies nécessaires pour l'implémentation de la US]  

## Impact sur la DB  

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]  

# Découpage en tâches  
- Tâche 1 
- Tâche 2 
...   

+ Estimation du temps de réalisation