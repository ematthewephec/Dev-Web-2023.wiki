# Description, intérêt et objectif

Us perso Auteur : Everard Matthew

Cette Us concerne la fonction facturation du site web, elle sera utilisé par chaque
client ou membre  qui souhaite confirmer une commande et la payer. <br>
client ou membre  clique sur un bouton confirmer panier [(us 3)](https://github.com/ematthewephec/Dev-Web-2023/wiki/US-03:-En-tant-que-client-ou-membre,-j’aimerais-avoir-accès-à-une-page-«-panier-»-afin-de-voir-les-articles-que-j'ai-choisi-dans-la-page-de-vente.), ensuite il est reçoit un mail facture avec son récapitulatif de commande ainsi queles informations nécessaires au paiement <br>
Cette facture permet la confirmation de la commande en la payant sous le délai imposé. <br>
 

client ou membre  recevra une facture par mail qui sera envoyer par notre site web en backend.<br>
Le design la page est simpliste et ressemble à une facturation classique dans le commerce. <br>
Le code sera en backend dans l'api (/facture). <br>
le commerçant peut aller sur le site la page admin(us page admin) qui lui affiche l'historique des commandes et leurs statuts quand il se connecte. <br>
Le commerçant peut vérifier et changer l'état de la commande. <br>
La facture sera envoyé par mail grâce à NodeMailer. <br>
La commande sera validé lors du paiement du client enregistré et de la confirmation du vendeur.
  




# Critères d'acceptation:

Présence du bouton confirmation de la commande sur la page panier(concerne [(us 3)](https://github.com/ematthewephec/Dev-Web-2023/wiki/US-03:-En-tant-que-client-ou-membre,-j’aimerais-avoir-accès-à-une-page-«-panier-»-afin-de-voir-les-articles-que-j'ai-choisi-dans-la-page-de-vente). mais nécessaire au fonctionnement de cette us).
Récupération des données commandes dans la db.
génération du mail.
envoi automatique du mail.
mail comportant les informations de la DB.



# Validations fonctionnelles spécifiques à la US
* la page est bien généré par Notre backend.
* Le client enregistré à la possibilité de payer sa commande . 
* Le client enregistré peut confirmer sa commande en la payant par virement bancaire.
* Le client enregistré reçois sa facture par mail reprenant un récapitulatif de sa commande ainsi que les informations de paiement.
* L'administrateur (commerçant) sait vérifier que le paiement à bien été effectué en regardant ses comptes bancaires.
* la génération du mail ainsi que son envoi est fonctionnel dès lors qu'il est reçu par le client avec les bonnes informations par le client.
* Le mail doit contenir le numéro de commande, numéro de compte, un récapitulatif de la commande ainsi que le montant.
* le mail doit contenir les explications de paiement et comment confirmer la commande.


  


# Validation Génériques:

* Le client a testé lui-même la US et l'a validée <br>
* Au moins un autre développeur a fait une "review de code" <br>
* Le code de la US est déployé sur la branche production <br>
* La documentation de la US est réalisée <br>


# Apparence / Layout:

### Emplacement:
La facture s'affiche dans la boite mail du client et est générée par le site web L'informateur ( en backend). <br>

## Contraintes:
Le client aimerait une solution de paiement non-automatiser afin de ne pas pénaliser un client en cas de petit retard supplémentaire au délais<br>
La maquette ci-dessous illustre un exemple de mail <br>
Le client à une préférence sur la méthode d'envoi par mail car ça permet au client de gardé le mail comme on garde un courrier.  <br>

## Dépendances techniques.
Cette page à besoin d'un backend fonctionnel. <br>
Que le package NPM de Nodemailer soit installé <br>
Que le serveur mail de L'informateur soit opérationnel.<br>
Que le backend et ses modules sont à jour et compatibles entre eux. <br>

## Impact Niveau de La DB.<br>
Les informations de commande ainsi que l'adresse mail sont récupérer en DB.<br>

## L'API:
La facture sera géré par du JS (en backend).L'api en backend Génère la facture en fonction des informations reçue par la DB. 

## Découpage en tache: 
* Il faut installer le pack NPM de NodeMailer. 
* Coder en backend la génération du mail.
* Coder les options d'envois du mail.
* Récupérer les données dans la DB.
* Ajouter les données récupérées dans la DB dans le mail avant envoi
* configurer l'envoi automatique du mail.



### Maquette:

![image](https://user-images.githubusercontent.com/64141240/234663538-30aa6e23-397d-452f-a2fd-254a1af59fef.png)



## Temps Estimé:
10H







 







 
 