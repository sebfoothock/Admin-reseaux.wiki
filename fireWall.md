Si vous avez envie de plus de sécurité, il est intéressant de déployer un fireWall.

- Vérifier tout d'abord que le firewall n'est pas déjà actif:
  - sudo ufw status
- S'il ne l'est pas:
  - sudo ufw enable
- Vérifier s'il est bien lancé et vérifier ces options:
  - sudo ufw status verbose
- Permettre à n'importe quel contenue d'entrée de base à travers le firewall:
  - sudo ufw default allow
- Permettre au service ssh de passer le firewall:
  - sudo ufw allow 22
- Ensuite, faites un reload du service de firewall:
  - sudo ufw reload
