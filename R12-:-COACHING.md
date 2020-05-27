# 1er coachings : 
Nous avons discuter avec le professeur de notre première idée et celui-ci nous a fait comprendre que c'était très risqué de ce lancé dedans nous avons donc décidé de changer d'idée de projet.

***

# 2ème coachings : 
Présentation des différentes technologies que nous allons utiliser. En front end ou back end. 
• Trouver les besoins spécifique du client. 
• User stories plus simple • Dessin d’écran 
• Expliquez diff entre symphony et laravel 
• Regardez pour des diff entre db mariadb mysql 
• Trouver pour le front end 
• (on invente pas des choses on se base sur d’autre site)… 
• Parler sur symphonie 
• Allez plus loin dans le back end

Le professeur nous a demandé de se renseigner sur les avantages et et les inconvéniant de chacunes des technologie disponible pour notre projet

***

# 3ème coachings : 
Présentation des différents avantages et inconvéniants des technologies choisie plus à la demande du professeur appronfidir nos recherche.

***

# 4ème coachings : 
présentation d'une ébauche du programme et explication sur le fonctionnement globale mais questions du professeurs 
1 si monture oas en stock qu'est ce que le site fait ? 
2 si on veut changer de monture et ou seulement de verre est ce possible ? 
3 Présetation de l'API 
4 Les fichiers sur le serveur ??


***

# Coaching du 22/04

### Prsentation du Backend (Arnaud ): 
Réalisation d'une api complète et sécurisé pour l'application:
- création de toutes les entités, relations entre celles-ci(Many-to-one en majorité)
- création fausse données via l' ORM fixtures et le Framework "Faker", faker générer des fausses valeurs compréhensibles par un humain et en français. 
- création de l'api  Hypermédia avec le Framework "Api Platform", grâce à ce framework l'api aura un modèle de maturité de richardson de niveau 3( utilisation du format JSON-LD ).
- création de la validation des données au niveau de l'api( controller celles-ci avant de les envoyer sur la DB )
- création d'un accès sécurisé à l'api via l'utilsation de token JWT( JSON WEB TOKEN) et donc d'un couple de clé privé/publique. Pour accèder à l'api il faut posséder un token sinon l'accès sera refusé.
### Prsentation du Frontend (Arnaud ): 
- utilisation de Encore , React ainsi que de Babel ( utilitaire permettant de compilé les fichiers JS de dernière génération vers des JS compatibles avec les moteurs de recherche).
- Page + route liste des clients, infos d'un client, liste des montures en stock.

- Developpement FrontEnd (Leon, Gregoire ) : 
Pas présent lors du coaching
***

# Coaching du 29/04
### Présentation avancement du frontEnd :
- Fonction ajout/modification d'un client via un formulaire responsive en fonction du mode(ajout/modification) avec validation des données en backEnd et redirection après envoie du formulaire.
- Affichage de notification via le bundle Toastify
- utilisation d'un écran de chargement en attendant la réponse de la requête Async via le bundle react-content-loader.
- Barre de recherche pour les clients et le stock. Il s'agit d'un filtre js sur notre tableau de données récupérées.
- Put vs Patch :
* Put : PUT est une méthode de modification de ressource où le client envoie des données qui mettent à jour la ressource entière. Il est utilisé pour définir complètement les informations d'une entité. PUT est similaire à POST dans la mesure où il peut créer des ressources, mais il le fait lorsqu'il existe un URI défini. PUT écrase l'entité entière si elle existe déjà et crée une nouvelle ressource si elle n'existe pas.

Par exemple, lorsque vous souhaitez modifier le prénom d'une personne dans une base de données, vous devez envoyer la ressource entière lorsque vous effectuez une demande PUT.
* Patch :Contrairement à PUT, PATCH applique une mise à jour partielle à la ressource.

Cela signifie que vous devez uniquement envoyer les données que vous souhaitez mettre à jour, et cela n'affectera ni ne changera rien d'autre. Donc, si vous souhaitez mettre à jour le prénom sur une base de données, vous ne devrez envoyer que le premier paramètre; le prénom.

### Problème actuel :
- Sélectionner une Commande monture/verres en fonction de la date via un select
- Modifier/créer une correction, commande verres, commande monture

***

# Coaching du 6/04
### Présentation sécurité de l'application: 
* utilisation du bundle security de symfony:
- mot de passe utilisateur cripté
- Utilisation d'un système d'authentification( firewalls ):
* Dans l'ordre registration, login,api et main.(⚠️ à l'ordre )
* Authentification des utilisateurs via une paire de clés privée/publique JSON Web Token :
Structure d'un jeton JWT :
   - Entête : L'en-tête se compose généralement de deux parties: le type du jeton, qui est JWT, et l'algorithme de signature utilisé, tel que HMAC SHA256 ou RSA.
   - Charge utile : La deuxième partie du jeton est la charge utile, qui contient les revendications. Les revendications sont des déclarations sur une entité (généralement, l'utilisateur) et des données supplémentaires.
   - Signature : La signature est utilisée pour vérifier que le message n'a pas été modifié en cours de route et, dans le cas de jetons signés avec une clé privée, il peut également vérifier que l'expéditeur du JWT est bien celui qu'il dit être.

Sans le jeton on l'utilisateur n'a accès ni à l'api, ni aux route privée de l'application.
- Utilisation des ACL ( access control list ) pour sécuriser certaines routes ( privateRoute dans le app.js ).
- En cours : Protection CSRF via le bundle security-csrf(utilsation de jeton  )

# Coaching du 13/05
### Présentation userStory
[liens vers le document](https://ephec-my.sharepoint.com/:x:/g/personal/he201562_students_ephec_be/EWb5O9vhYHVKigVgH1qUJ8ABZ7ewIO5ncnAxAo0mIXILow?e=7XwDKM)