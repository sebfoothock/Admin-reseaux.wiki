- Vous devez tout d'abord créer l'image:
  - sudo docker pull sameersbn/bind:latest
- Ensuite lancer le container:
  - sudo docker run --name bind -d --restart=always \
  --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp \
  --volume /home/seb/bind:/data \
  sameersbn/bind:latest
    - En ce qui concerne le volume à vous de choisir où se placera tous les fichiers de configuration du serveur DNS.
- Dernière chose à faire, mais pas des moindres, il faut configurer certains fichiers qui se trouvent dans le nouveau répertoire que vous venez de créer (ils se trouvent tous dans /etc du nouveau répertoire):
  - Dans le fichier "named.conf.local", il faut déclarer, pour votre domaine, quel est votre fichier de zone principale.
  - Si vous voulez que votre serveur DNS soit en même temps votre résolveur DNS, vous pouvez mettre: récursion yes
  - Bien sûr il ne faut surtout pas oublier le principale, votre fichier de zone !. Configuré le selon vos services.


