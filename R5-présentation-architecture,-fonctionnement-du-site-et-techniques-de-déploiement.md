### Architecture de l'application
***
* Le dossier "bin"<br>
Ce dossier contient les exécutables disponibles dans le projet, que ce soit ceux fournis avec le framework (la console Symfony) ou ceux des dépendances (phpunit, simple-phpunit, php-cs-fixer, phpstan).

* Le dossier "assests"<br>
Ce dossier contient composants React, js et css.

* Le dossier "config"<br>
Il contient toute la configuration de notre application, que ce soit le framework, les dépendances (Doctrine, Twig, Monolog) ou encore les routes.

* Le dossier "public"<br>
Par défaut, il ne contient que le contrôleur frontal de votre application, le fichier dont la responsabilité est de recevoir toutes les requêtes des utilisateurs.

Seul ce dossier doit être accessible de l'extérieur.

* Le dossier "src"
C'est ici que se trouve notre application ! Contrôleurs, écouteurs d'événements, modèles et tous nos services vont se trouver dans ce dossier. C'est également dans ce dossier que se trouve le "moteur" de notre application, le kernel.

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

* Le dossier "vendor"<br>
Ce dossier contient notre chargeur de dépendances (ou "autoloader") et l'ensemble des dépendances de notre projet installées à l'aide de Composer.