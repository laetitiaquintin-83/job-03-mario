# 🍄 Job 03 : Déploiement et gestion de Super Mario

## 1. Acquisition de l'image
L'image citée dans l'énoncé comportait une erreur. J'ai donc récupéré l'image correcte :
- Image : `pengbai/docker-supermario`
![Succès Pull](./images/02-pull-success.png)

## 2. Lancement des instances
J'ai lancé deux instances de Mario sur des ports différents via le terminal :
- Instance 1 (port 8600) : `mario-cli`
- Instance 2 (port 8601) : `mario-desktop`
![Run CLI](./images/04-run-cli.png)

### Rendu en jeu
Voici les accès aux deux serveurs de jeu :
- **Port 8600 :** ![Jeu 1](./images/05-mario-jeu-1.png)
- **Port 8601 :** ![Jeu 2](./images/07-mario-jeu-2.png)

## 3. Nettoyage du système
Pour finir, j'ai arrêté et supprimé les conteneurs :
![Stop](./images/08-stop-all.png)
![Remove](./images/09-rm-all.png)