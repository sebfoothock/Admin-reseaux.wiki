Pour le serveur web, nous avons nous même créer notre dockerfile, celui-ci se trouve dans le github dans le sous-répertoire webserver.

La procédure à suivre pour créer le serveur web est la suivante:
 - Vous devez créer un fichier qui va contenir les commandes du Dockerfile. Dans ce même répertoire, vous devez créer le 
 fichier de configuration de apache(qui va contenir les VirtualHosts ou autres options) ainsi que le répertoire qui contient 
 les pages web de votre site.
 - Vous devez, dans le répertoire ou vous avez placé le dockerfile et fichier de configuration, faire la commande:
    - sudo docker build -t webserver . 
    - cela va créer l'image sur base du dockerfile.
 - Une fois l'image en place, vous ne devez plus que lancé le container sur base de l'image:
    - sudo docker run --name webserver -d -p 80:80 -v /home/seb/projet/Pages:/var/www/site webserver
    - En ce qui concerne le volume, vous devez mettre le chemin du répertoire dans lequel se trouve vos pages web
Avec cela vous aurez un serveur web opérationnel. 
# ATTENTION !
Si vous modifiez le fichier de configuration ou le dockerfile vous êtes obligé de reconstruire l'image et donc forcément le container.


