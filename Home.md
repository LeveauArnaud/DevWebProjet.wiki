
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

Dans la même logique nous allons utiliser PhpMyAdmin pour administrer notre base de donnée MySql. 

Système relationnel open source très rapide, simple à utiliser mais il n’est pas utile si l’on veut travailler avec une grande base de données.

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

# FrontEnd

utilisation de Webpack Encore, Bootstrap, React ainsi que de Babel. ( utilitaire permettant de compilé les fichiers JS de dernière génération vers des JS compatibles avec les moteurs de recherche).
* Webpack Encore : Bundle de symfony permettant de compiler tous les fichiers js et css de notre application en un fichier respectif.
* React : Bibliothèque JavaScript permettant de faciliter la création des composants/page. On peut y créer nos propres composants de plus react utilise le principe d'état donc à chaque changement d'état il recharge le composant et/ou page.
* Babel : pour écrire du js avec le dernier standard ECMAScript. 
* Bootstrap : C'est un framework avec un ensemble de codes HTML et CSS et d'autres éléments interactifs.


## [ maquette ]

[lien vers notre maquette réalisée avec le logiciel Axure](https://vmwi7p.axshare.com/)

## [ trello ]
[lien vers trello](https://trello.com/b/O63SzZ3C/projet-de-d%C3%A9veloppement-web)

# SOURCES
***
[symfony](https://openclassrooms.com/fr/courses/5489656-construisez-un-site-web-a-l-aide-du-framework-symfony-4/)<br>
[Twig](https://twig.symfony.com/)
[API](https://symfony.com/doc/current/doctrine.html)
[DOC API](https://symfony.com/doc/master/bundles/NelmioApiDocBundle/index.html)
https://symfonycasts.com/screencast/doctrine-relations/comment-entity