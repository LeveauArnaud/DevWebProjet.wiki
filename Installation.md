Pour faire fonctionner notre application, il faut commencer par installer : 
* php :
* composer :
 ### script d'installation
***
`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'e0012edf3e80b6978849f5eff0d4b4e4c79ff1609dd1e613307e16318854d24ae64f26d17af3ef0bf7cfb710ca74755a') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php composer-setup.php --filename=composer
php -r "unlink('composer-setup.php');"`


* symfony :
 ### script d'installation
***
`curl -sS https://get.symfony.com/cli/installer | bash  `
# SOURCES
***
[https://getcomposer.org/doc/00-intro.md](https://getcomposer.org/doc/00-intro.md)<br>
[https://symfony.com/download](https://symfony.com/download)