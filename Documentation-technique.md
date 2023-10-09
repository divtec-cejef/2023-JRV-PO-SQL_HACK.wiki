# Mise en place du stand
## Checklist matériel
- 2 tables et 2 chaises
- 2 écrans avec câbles d'alimentation
- 2 NUC avec câbles d'alimentation, installés avec W11 et Google Chrome.
- 2 clavier/souris
- 2 câbles HDMI
- 2 câbles ethernet
- 2 multiprises
## Installation
1. Placez les tables et les chaises au bon endroit dans la salle selon les directives.
2. Ouvrir les tables, vérifiez que chaque table contient une multiprise et un câble ethernet.
3. Branchez les câbles d'alimentation des NUC/écrans aux multiprises.
4. Branchez le câble ethernet au NUC.
5. Branchez le câble HDMI de l'écran au NUC.
6. Branchez les périphériques USB au NUC.
7. Faire en sorte d'avoir un câble management propre.
8. Refermez les tables en faisant attention qu'aucun câble bloque la table.
9. Vérifiez que les NUC et les écrans s'allument et que vous êtes connecté à internet.
10. Créez un raccourci web sur le bureau avec Google chrome comme navigateur, lien du site : sqlhack.divtec.me



# Développement
## Récupération du projet Github
1. Clonez le projet Github en local dans Webstorm --> Git>Clone>"le nom du repository".
2. Se placer dans l'application Vue --> "cd vue-app".
3. Installer le package Vite --> "npm install vite".
4. Lancer l'application en local --> "npm run dev".

# Déploiement en ligne
1. Dans Webstorm, faire une connexion à son serveur ftp en allant dans Tools>Deployment>configuration.
   - Manager : https://manager.infomaniak.com/ftp
   - Serveur : 9e253.ftp.infomaniak.com
   - User : 9e253_sqlhack
   - Mdp : ugP3iI7Vxvzh7oBJ
2. Faire un "npm run build" dans la console de son projet.
3. Mettre le fichier index.html + assets du dossier dist dans le bonne endroit du serveur ftp.
4. Mettre les fichiers DB et requestDB dans le serveur ftp et ajustez les lien de index.html.
5. Votre site est en ligne et fonctionne correctement.
