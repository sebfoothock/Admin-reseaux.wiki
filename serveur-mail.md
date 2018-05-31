# Commençons par le commencement:
- Tout d'abord faites un pull de l'image:
  - sudo docker pull tvial/docker-mailserver:latest
- Ensuite télécharger les fichiers suivants:
  - curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh
  - curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist
  - curl -o environnement.env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist

    - Le premier fichier va servir pour stocker toutes les fonctions dont nous aurons besoin lors de la création du serveur.
    - Le second est le fichier qui va servir à lancer le container avec toutes ces options (variables d'environnements, ports, 
  volume, nom de l'image, domaine de votre site, nom du container, ...).
    - Le dernier sert justement à stocker toutes les variables d'environnements qu'utilise le docker-compose (le fichier de 
  configuration du serveur mail)
- Pour pouvoir avoir accès aux fonctions du fichier setup.sh, il faut changer les permissions avec la commande:
  - sudo chmod 755 setup.sh
- Ensuite, nous pouvons créer les divers utilisateurs mails:
  - ./setup.sh email add <user@domain> <password>
- Pour plus de sécurité, on peut mettre une clé qui va chiffrer les mails que l'on envoie et que l'on reçoit et vérifier que c'est bien un système autorisé:
  - ./setup.sh config dkim
  - Il ne faut surtout pas oublier de mettre cette clé dans le fichier de zone du DNS(se sera la clé publique).
- Il faut s'assurer par après que docker-compose est installé.
- Si c'est le cas: 
  - sudo docker-compose up -d mail
- Et nous sommes enfin prêt à utiliser notre serveur mail, il suffit de télécharger un client mail (par exemple thunderbird).