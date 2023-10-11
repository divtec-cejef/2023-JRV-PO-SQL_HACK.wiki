# 1 Mise en place du stand
## 1.1 Checklist matériel
- 2 tables et 2 chaises
- 2 écrans avec câbles d'alimentation
- 2 NUC avec câbles d'alimentation, installés avec W11 et Google Chrome.
- 2 clavier/souris
- 2 câbles HDMI
- 2 câbles ethernet
- 2 multiprises
## 1.2 Installation
1. Placer les tables et les chaises au bon endroit dans la salle selon les directives.
2. Ouvrir les tables, vérifier que chaque table contient une multiprise et un câble ethernet.
3. Brancher les câbles d'alimentation des NUC/écrans aux multiprises.
4. Brancher le câble ethernet au NUC.
5. Brancher le câble HDMI de l'écran au NUC.
6. Brancher les périphériques USB au NUC.
7. Faire en sorte d'avoir un câble management propre.
8. Refermer les tables en faisant attention qu'aucun câble bloque la table.
9. Vérifier que les NUC et les écrans s'allument et que vous êtes connecté à internet.
10. Créer un raccourci web sur le bureau avec Google chrome comme navigateur, lien du site : sqlhack.divtec.me
## 1.3 Checklist démarrage du stand
1. Allumer les NUC et les écrans.
2. Cliquer sur le raccourci web qui se trouve sur le bureau pour démarrer le jeu.
3. Vérifier que le navigateur utilisé est Google et pas un autre.
4. Appuyer sur F11 pour mettre en pleine écran.
5. Reload la page à chaque fois pour recommencer le jeu si il n'est pas arrivé au bout.
6. Où bien cliquer sur le bouton recommencer à la fin du jeu si il a réussi.

# 2 Mise en place de l'environnement de développement
1. Cloner le projet Github en local dans Webstorm --> Git>Clone>"le nom du repository".
2. Aller dans le terminal du projet Webstorm
3. Se placer dans l'application Vue --> "cd vue-app".
4. Installer le package Vite --> "npm install vite".
5. Lancer l'application en local --> "npm run dev".

# 3 Déploiement en ligne
1. Dans Webstorm, faire une connexion à son serveur ftp en allant dans Tools>Deployment>configuration.
   - Manager : https://manager.infomaniak.com/ftp
   - Serveur : 9e253.ftp.infomaniak.com
   - User : 9e253_sqlhack
   - Mdp : ugP3iI7Vxvzh7oBJ
2. Faire un "npm run build" dans la console de son projet.
3. Mettre le fichier index.html + assets du dossier dist dans le bon endroit du serveur ftp.
4. Mettre les fichiers DB et requestDB dans le serveur ftp.
5. Dans index.html, modifié les liens des fichiers de la DB, exemple 'src/DB/DataBase.js' --> 'DB/DataBase.js'.