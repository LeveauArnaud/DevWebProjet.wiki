
### **PROJET Dév. informatique avancé : web**
***
## [R1 : présentation ]
## GROUPE 8
* Arnaud Leveau
* Grégoire Antoine
* Léon Servais
## Client
Le client est un Opticien qui possède plusieurs points de ventes dans le Hainaut.

## Besoin du client
Notre client désire une application web permettant la gestion des clients.

## Fonctions de l’application

Pour utiliser l’application chaque employé devra s’identifier avant de pouvoir utiliser l’application. Une fois connecté il aura un accès total : recherche de client, affichage dynamique de ses données/ commandes, modification des données, ajout nouveau client, nouvelle commande, etc.

L’application sera composée dans les grandes lignes :
-	Une interface utilisateur pour chaque employé.
-	L’ajout d’un nouveau client via un formulaire ou via sa carte d’identité.
-	L’ajout de la correction du client ainsi que le nom du prescripteur + date de la réalisation de celle-ci. 
-	L’ajout de commande avec un suivit de l’état de celle-ci ( verres/lunettes commandées, terminées ).
-	Une gestion du stock de lunettes en magasin.
-	Remplir les documents INAMI automatiquement.

## [ technologie ]
# R4 : Backend

Nous avons décidé de faire tourner notre application sur un serveur Apache et d’utiliser la technologie PHP.
![Symfony logo](https://www.google.com/url?sa=i&url=https%3A%2F%2Fsymfony.com%2Flogo&psig=AOvVaw05Bme0Ps7pcZeb8kGeBVpA&ust=1583856080941000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCNC7y-rhjegCFQAAAAAdAAAAABAD)

Nous utiliserons donc le framework SYMFONY, en plus d’une documentation bien fournie c’est un framework php avec l’une des plus grande communauté, utile en cas de problème. Grâce à sa grande modularité notre application sera stable mais aussi performante, idéal pour une application professionnelle.

Dans la même logique nous allons utiliser comme SGBDR MYSQL très rapide, simple d'utilisation et qui fait partie des logiciels de gestion de base de données les plus utilisés au monde tel que Microsoft SQL Server ou PostgreSQL. 

### Structure du framework Symfony
***

Le Framework est composé de 9 gros dossiers et 4 fichiers, dont le rôle est le suivant : 
* Le dossier "bin"<br>
Ce dossier contient les exécutables disponibles dans le projet, que ce soit ceux fournis avec le framework (la console Symfony) ou ceux des dépendances (phpunit, simple-phpunit, php-cs-fixer, phpstan).

* Le dossier "config"<br>
Il contient toute la configuration de notre application, que ce soit le framework, les dépendances (Doctrine, Twig, Monolog) ou encore les routes.

* Le dossier "public"<br>
Par défaut, il ne contient que le contrôleur frontal de votre application, le fichier dont la responsabilité est de recevoir toutes les requêtes des utilisateurs.

Seul ce dossier doit être accessible de l'extérieur.

* Le dossier "src"
C'est ici que se trouve notre application ! Contrôleurs, formulaires, écouteurs d'événements, modèles et tous nos services vont se trouver dans ce dossier. C'est également dans ce dossier que se trouve le "moteur" de notre application, le kernel.

.<br>
├── Controller<br>
├── Entity<br>
├── Kernel.php<br>
├── Migrations<br>
└── Repository<br>

* Le dossier "tests"<br>
Dans ce dossier se trouvent les tests unitaires, d'intégration et d'interfaces.

Par défaut, l'espace de nom du dossier tests est  App\Tests  et celui du dossier src est  App .

* Le dossier "templates"<br>
Ce dossier contient les gabarits qui sont utilisés dans notre projet. Par exemple, si dans un contrôleur on fait :

`<?php

$this->render('foo.html.twig');`<br>
 Alors le gabarit sera localisé dans le dossier templates templates/foo.html.twig .

* Le dossier "translations"<br>
Symfony fournit un composant appelé Translation capable de gérer de nombreux formats de traductions, dont les formats yaml, xliff, po, mo... Ces fichiers seront situés dans ce dossier.

* Le dossier "var"<br>
Ce dossier contient trois choses principalement :

les fichiers de cache dans le dossier cache ;

les fichiers de log dans le dossier log ;

et parfois, si le framework est configuré pour gérer les sessions PHP dans le système de fichiers, on trouve le dossier sessions.

Les fichiers de cache et de log sont créés en fonction de l'environnement exécuté :

.<br>
├── cache<br>
│ └── dev<br>
└── log<br>
 └── dev.log<br>

* Le dossier "vendor"<br>
Ce dossier contient notre chargeur de dépendances (ou "autoloader") et l'ensemble des dépendances de notre projet PHP installées à l'aide de Composer.

# R3 : FrontEnd

utilisation de Webpack Encore, Bootstrap, React ainsi que de Babel. ( utilitaire permettant de compilé les fichiers JS de dernière génération vers des JS compatibles avec les moteurs de recherche).
* Webpack Encore : Bundle de symfony permettant de compiler tous les fichiers js et css de notre application en un fichier respectif.
* React : Bibliothèque JavaScript permettant de faciliter la création des composants/page. On peut y créer nos propres composants de plus react utilise le principe d'état donc à chaque changement d'état il recharge le composant et/ou page.
* Babel : pour écrire du js avec le dernier standard ECMAScript. 
* Bootstrap : C'est un framework avec un ensemble de codes HTML et CSS et d'autres éléments interactifs.

* Nos composants React se trouvent dans le dossier "assets"<br>

## [ maquette ]

[lien vers notre maquette réalisée avec le logiciel Axure](https://vmwi7p.axshare.com/)

## [ R2,R11 : Users Stories et gestions des tâches ]
[lien vers le fichier excel](https://ephec-my.sharepoint.com/personal/he201562_students_ephec_be/_layouts/15/Doc.aspx?sourcedoc=%7Bdb3bf966-60e1-4a75-8a05-601f5a9427c0%7D&action=default&slrid=cb86569f-50bd-1000-2499-a0a1713ec2eb&originalPath=aHR0cHM6Ly9lcGhlYy1teS5zaGFyZXBvaW50LmNvbS86eDovZy9wZXJzb25hbC9oZTIwMTU2Ml9zdHVkZW50c19lcGhlY19iZS9FV2I1Tzl2aFlIVktpZ1ZnSDFxVUo4QUJaN2V3SU81bmNuQXhBbzBtSVhJTG93P3J0aW1lPVhpMm5GejhDMkVn&cid=2a337f4c-4b1f-4fb8-bba2-ae743516df67)

## [ R11 : Gestion du temps ]

[lien vers le résumé clockify ](https://ephec-my.sharepoint.com/:b:/g/personal/he201562_students_ephec_be/ETMUg2WZ5npDtaC-1PmFwJcB3N-xInRN3e7j_xPF1709vA?e=U2D4tn)

## [ R6 : Diagramme des classes ]

[lien vers le diagramme](https://ephec-my.sharepoint.com/:i:/g/personal/he201562_students_ephec_be/EalonAXKN39NqksO8tFWXvgBR_gryP-P6vYZ3NZqww3wwA?e=kq3c9S)

## [ R8 : Diagramme DB ]

[lien vers le diagramme](https://ephec-my.sharepoint.com/:b:/g/personal/he201562_students_ephec_be/EXauTTPlM5FHvxz3vNPpX1UBImOXexhFlHFyPBZfgLr-5A?e=lFSahZ)

## [ R9 : Document API REST ]

[lien vers la documentation de l'api](https://dev-web-projet-optical-app.herokuapp.com/api)

## [ R13 : Tests unitaire ]

Etant seul je n'ai malheureusement pas eu le temps de réaliser de tests unitaires.

## [ R18,R19 : Fonctionnement du groupe ]

Nous avons commencé le projet avec les besoins d'un client avocat malheureusement ce projet ne répondait aux aspects demandés, nous avons donc recherché un nouveau client. Après plusieurs recherches, nous avons trouvé notre client opticiens.

Pour la gestion du temps et des taches, nous avons utilisés clockify ainsi qu'un tableau excel.
Chaque membre devait travailler dans sa branche gitHub avec des commits réguliers et des merges dans la branche Master lorsqu'une TT était fonctionnelle. 
Malheureusement je me suis retrouvé seul pour la suite du projet.


# R16 : SOURCES
***
[symfony](https://openclassrooms.com/fr/courses/5489656-construisez-un-site-web-a-l-aide-du-framework-symfony-4/)<br>
[Twig](https://twig.symfony.com/)
[API](https://symfony.com/doc/current/doctrine.html)
[DOC API](https://symfony.com/doc/master/bundles/NelmioApiDocBundle/index.html)
https://symfonycasts.com/screencast/doctrine-relations/comment-entity