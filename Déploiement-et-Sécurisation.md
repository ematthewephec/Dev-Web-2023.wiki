# Déploiement
## Choix du serveur d'hébergement

Nous avons choisi d'utilisé un VPS pour notre hébergement. Celui ci nous offre une total liberté dans la configuration qu'on lui apporte et qui nous assure un maximum de liberté. Sur le VPS on a choisi d'utiliser des container pour pouvoir mettre nos différent services dessus.   
Pour avoir accès à ce VPS on a un abonnement mensuelle.

## Technique de déploiement

Comme dit précédemment nous avons utlisé docker pour lacer tout nos service.    
Voici les configuration de nos différents Dockerfile : 

### Frontend
Ici dans un premier temps on va build notre frontend pour ensuite copier le dossier créer à l'étape précédente pour le mettre dans nginx.   
NGINX est un serveur web open-source utilisé pour la diffusion de contenu en ligne. NGINX est reconnu pour sa haute performance, sa fiabilité et sa capacité à gérer efficacement de nombreux utilisateurs simultanément. 

```
FROM node:14 AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:latest
COPY --from=builder /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Backend 
Ici on crée le container du backend avec le contenu et les dépendances pour qu'il soit complet.   

```
FROM node:14
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 5000
ENTRYPOINT ["tail" , "-F" , "/dev/null"]
```

### DB 
Pour le container DB, on va importer un fichier qui crée la base de donnée avec son contenu par défaut.  

```
FROM mysql:latest
COPY initdb.sql /docker-entrypoint-initdb.d/
COPY db.sql /docker-entrypoint-initdb.d/
```

Il est tout naturel que avant de créer les contenu il faut copier le repo github dans le VPS, d'installer les dépendances. Il faut aussi faire attention au paramètre présent dans le code "local" qui n'aura plus les même variable pour récupérer les informations. Dans notre cas ces paramètres son remplacer pour notre projet par les ip et ports des containers.

# Sécurisation 
## Analyse de la sécurité

### Biens à protéger

- Code 
  * les différents éléments d'accès doivent rester secret
  * notre code doit rester non modifier 
- DB 
  * les données utilisateur doivent absolument être inaccessible 
  * les mots de passe doivent être illisible
  * la disponibilité est importante car le site ce base sur la db   
- Serveur
  * il doit être protéger contre les différentes attaque extérieur qui pourrait compromettre son accès.

### Risques

- Code 
  - Fuite des information de connexions dans le code 
  - Modification de notre code sans notre consentement 
- DB
  - Attaque par injection SQL
  - Risque d'accès à la base de donnée si jamais accès au VPS 
- Serveur  
  - Attaque pas brute force pour accéder a notre VPS
  - DDoS ce qui rendrais notre VPS inaccessible et donc plus accès au site

### Contre-mesures

- Code
  - Donnée de connexion dans un fichier .env 
- DB
  - Configuration d'utilisateur avec mot de passe fort
- Server
  - Identification par user ssh 
  - fail2ban 


## Validation de la sécurité

On n'as pas pu faire un teste de sécurité complet.

## Cadre légal

### Contraintes légales

Nous avons des contraintes vis à vis des utilisateur de notre application et de leur donnée personnelles. Effectivement nous prenons des informations sur les personnes pour l'identification et la connexion , de plus nous avons aussi besoins de sécuriser les informations lors du payements des produits. 

### Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

## Bilan de la sécurisation

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]



















































