     

# Description, intérêt et objectif  

En tant que client ou membre, j'aimerais accéder à une page de commande afin de revoir les articles que j'ai achêté.
Dans cette user story, l'utilisateur connecté à la possibilité de voir la liste des différentes commandes qu'il a eu à passer sur le site; ainsi, ça lui permettra soit de recommander ce qu'il à déjà eu à commander, soit à juste voir son historique de commande à des fins personnelles.

# Critères d'acceptation  

Pour concidérer cette user story comme terminé, il faudra que certains critères soient valider à savoir:

- Seul un client/membre peut avoir accès à cette page
- que la page soit accéssible en suivant le chemin qui sera fourni plus bas
- Lorsque  la page s'ouvre, qu'on puisse distinguer :
	- une partie contennant la liste des commandes
	- un bouton "Trier" qui va permettre de trier les commandes de la plus anciènne à la plus récente ou inversément
	- pour un commande donnée, on doit pouvoir voir le detail de la comande ( numéro de commande, date de la commande, nom de l'article commandé, et le montant de la commande)

## Validations fonctionnelles spécifiques à la US  

* Lorsque l'utilisateur non connecté clique sur le bouton "Se connecter" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de connexion.    
* Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire :      
	- Si les informations respectent sont correctement saisis (identifiant et ot de passe correct) l'utilisateur est redirigé vers la page d'accueil    
	- Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.  
* Une fois connecté et etant dans la page d'accueil il clique qur l'icone représentant le dashbord; lorque le dashboard s'affiche, il clique ensuite "Mes commandes" et il sera redirigé vers la pages epertoriant ses commandes.
* Lorsque le client/memebre arrive sur la page des commandes et clique sur le bouton "Trier" tout en haut à gauche de la page, il reçoit une liste déroulante "Du plus récent au plus ancien", "Du plus ancien au plus récent" et l'utilisateur pourra faire son choix de trie.

## Validations génériques  

* La US est couverte par plusieurs tests unitaires, et tous les tests passent 
* Le taux de couverture de test de la US est de min 80 % 
* Le client a testé lui-même la US et l'a validée 
* Au moins un autre développeur a fait une "review de code" 
* Le code de la US est déployé sur la branche production 
* La documentation de la US est réalisée 
* Le resultat final respecte les critères de validation
* Le resultat final respecte le graphique de sa maquette

# Apparence / Layout  

## Emplacement 

En tant qu'utilisateur <b> non connecté</b>, pour atteindre la page des commandes, il faut:
   - Ouvrir son navigateur et entrer l'url du site
   - une fois le site ouvert, cliquer sur le bouton "Se connecter " et entrer ses données.
En tant qu'utilisateur connecté ( client/membre) : 
   - un fois connecter, être rediriger vers la page d'accueil
   - cliquer sur le bouton " Dashboard" dans n'importe quelle page du site
   - cliquer sur "Mes commandes"

## Maquettes  
[Maquette](https://www.canva.com/design/DAFAYz9Unpg/kUfUzt3Snb11ZM3LWgVqFA/view?utm_content=DAFAYz9Unpg&utm_campaign=designshare&utm_medium=link&utm_source=publishsharelink)
# Dépendances techniques  

## Prérequis  

Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US 
- la page de connexion ou de création de compte (et le formulaire)
- la page d'accueil avec le bouton "Dashboard"
- mise en place du backend
- Relier le Backend et le Frontend 
- créer la table "commandes" dans la base de données

## Utilisation de l'API  

[Liste des endpoints de l'API utilisés]  

## Librairies  

[Librairies nécessaires pour l'implémentation de la US]  

## Impact sur la DB  

Utilisation de la DB en lecture sur la table des commandes

# Découpage en tâches  
- Tâche 1 
- Tâche 2 
...   

+ Estimation du temps de réalisation 12h