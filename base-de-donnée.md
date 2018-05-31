- Tout d'abord il faut faire un pull de l'image en question:
  - sudo docker pull mysql/mysql-server:latest
- Ensuite créer le container sur base de l'image ajouté précédemment et par la même occasion créer le user avec la base de données:
  - sudo docker run --name=mysql1 -d -p 3306:3306 -e MYSQL_USER=seb -e MYSQL_PASSWORD=seb -e MYSQL_DATABASE=projet 
  mysql/mysql-server:latest
- Pour pouvoir entrer dans la base de données a proprement parlé, il faut:
  - sudo docker exec -ti mysql1 bash
- Une fois dans le bash du container, il faut se log sur son client créé précédemment:
  - mysql -useb -p projet
- Il ne reste plus qu'à créer les tables et y insérer les données.
