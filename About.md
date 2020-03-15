### **PROJET Dév. informatique avancé : web**
***
## [ présentation ]
## GROUPE 8
* Arnaud Leveau
* Grégoire Antoine
* Léon Servais
## Client
Le client est un Opticien qui possède plusieurs points de ventes dans le Hainaut.

## Besoin du client
Notre désire une application web permettant la gestion des clients, ventes ainsi que du stock.

## Fonctions de l’application

Pour utiliser l’application chaque employé devra s’identifier avant de pouvoir utiliser l’application. Une fois connecté il aura un accès total : recherche de client, affichage dynamique de ses données/ ventes, modification des données, ajout nouveau client, nouvelle commande, etc.

L’application sera composée dans les grandes lignes :
-	Une interface utilisateur pour chaque employé.
-	L’ajout d’un nouveau client via un formulaire ou via sa carte d’identité.
-	L’ajout de la correction du client ainsi que le nom du prescripteur + date de la réalisation de celle-ci. 
-	L’ajout de commande avec un suivit de l’état de celle-ci ( verres/lunettes commandées, terminées ). 
-	Lorsque la commande passe à l’état « terminé » le client reçoit un mail.
-	Envoyer un mail avec bon de promo pour anniversaire client.
-	Une gestion du stock de lunettes en magasin.
-	Remplir les documents INAMI automatiquement.
-	SI possible lier palpeur(scanner forme lunettes) avec le programme.
-	Récupérer données optométrie pour les lier à la fiche client.

## [ technologie ]
# Backend

Nous avons décidé de faire tourner notre application sur un serveur Apache et d’utiliser la technologie PHP.
![Symfony logo](https://www.google.com/url?sa=i&url=https%3A%2F%2Fsymfony.com%2Flogo&psig=AOvVaw05Bme0Ps7pcZeb8kGeBVpA&ust=1583856080941000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCNC7y-rhjegCFQAAAAAdAAAAABAD)
Nous utiliserons donc le framework SYMFONY, en plus d’une documentation bien fournie c’est un framework php avec l’une des plus grande communauté, utile en cas de problème. Grâce à sa grande modularité  notre application sera stable mais aussi performante, idéal pour une application professionnelle.
### Structure du framework Symfony
***

Le Framework est composé de 9 gros dossiers et 4 fichiers, dont le rôle est le suivant : 
* Le dossier "bin"<br>
Ce dossier contient les exécutables disponibles dans le projet, que ce soit ceux fournis avec le framework (la console Symfony) ou ceux des dépendances (phpunit, simple-phpunit, php-cs-fixer, phpstan).

* Le dossier "config"<br>
Ce dossier a fait l'objet d'un chapitre complet de ce cours. Il contient toute la configuration de votre application, que ce soit le framework, les dépendances (Doctrine, Twig, Monolog) ou encore les routes.
Dans la même logique nous allons utiliser PhpMyAdmin pour administrer notre base de donnée MySql. Système relationnel open source très rapide, simple à utiliser mais il n’est pas utile si l’on veut travailler avec une grande base de données.

## [ maquette ]

[lien vers notre maquette réalisée avec le logiciel Axure](https://y4hgqb.axshare.com/)

***
