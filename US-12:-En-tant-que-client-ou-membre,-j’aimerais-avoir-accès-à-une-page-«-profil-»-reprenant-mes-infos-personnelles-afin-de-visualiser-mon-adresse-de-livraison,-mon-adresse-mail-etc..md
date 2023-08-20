# Description, intérêt et objectif

Us perso Auteur : François Temmerman
 
Cette User Story concerne un utilisateur de type "client". <br>
En tant qu'utilisateur j'aimerais avoir accès à une page "Profil".
Celle ci reprendrait mes informations personnelles liées à mon compte. Je désire y voir mes données telles que, nom, prénom, adresse e-mail, adresse de livraison (rue, ville, code postal)


# Critères d'acceptation:

Page Affichant les informations de l'utilisateur.
* Nom
* Prénom
* Adresse e-mail
* Rue
* Ville
* Code postal


# Validations fonctionnelles spécifiques à la US
* les données de l'utilisateur sont fournies par le backend.
* Les données sont affichées. 


# Validation Génériques:

* Le client a testé lui-même la US et l'a validée <br>
* Au moins un autre développeur a fait une "review de code" <br>
* Le code de la US est déployé sur la branche production <br>
* La documentation de la US est réalisée <br>


# Apparence / Layout:

### Emplacement:
Champs texte générée par le front et compléter par le backend. <br>

## Contrainte:
Gérer le cas ou l'adresse mail entrée est déjà utilisée pour un autre compte.


## Dépendances techniques.
Cette page à besoin d'un backend fonctionnel. <br>


## Impact Niveau de La DB.<br>
Toutes les informations de l'utilisateur se trouvent en backend et seront enregistrés en DB également une fois la modification terminées.<br>

## L'API:
Une api fournira les informations profil provenant de la db.

## Découpage en tache: 
* Créer un page web avec les champs texte. 
* Récupérer et afficher les données dans les champs correspondant.
* Afficher un bouton de modification affichant des champs input pour la modification.
* Afficher un bouton permettant d'enregistrés les données.
* Envoyer les données au backend.
* Enregistré les données en db.



### Maquette:


## Temps Estimé:
12h