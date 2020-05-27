## Présentation sécurité de l'application:
 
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

* Nous aurions aimer ajouter une protection CSRF via le bundle security-csrf de symfony malheureusement par manque de temps nous n'avons pas eu le temps.