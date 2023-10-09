# 1. Description
Créer un jeu où le visiteur aura le rôle d'un hacker. Il doit aider son ami qui est voleur à voler une voiture dans un garage. Pour ce faire, le hacker a à disposition la base de données du garage. Le voleur va lui demander par message des informations que le hacker va récupérer en utilisant des requêtes SQL.
# 2. Déroulement du jeu
1. Le voleur demande une information.
   * Envoie moi le mot de passe de l'alarme, il me semble que c'est la date de naissance de M.Dupont (patron).
2. Le hacker doit trouver le mot de passe et lui envoyer.
   * Requête à faire : SELECT date_naissance FROM tb_employer WHERE nom like 'Dupont';
   * Le hacker récupère la bonne date de naissance et l'envoie par message au voleur.
3. Le voleur entre dans le garage et désactive l'alarme. Il demande maintenant de changer le propriétaire de la tesla d'un client.
   * Modifie le propriétaire de la tesla noire et met la à mon nom.
4. Le hacker modifie le propriétaire
   * Requête à faire : SELECT propriétaire FROM tb_voiture WHERE marque like 'tesla';
   * 2ème requête à faire : UPDATE voiture SET propriétaire = 'nom_voleur' WHERE propriétaire like 'proprio_trouvé';
   * Une fois la requête update faite, le voleur envoie un message de validation au hacker pour lui dire que c'est bon.
5. Le voleur récupère la voiture et part avec. 

https://www.figma.com/file/SZORksf3EcdOOp5a41aD89/SQL-Hack?node-id=0%3A1&t=YCmynZo5SRfoEHFU-1

# 3. Checklist démarrage du stand
1. Allumer les NUC et les écrans.
2. Cliquez sur le raccourci web qui se trouve sur le bureau pour démarrer le jeu.
3. Vérifiez que le navigateur utilisé est Google et pas un autre.
4. Appuyez sur F11 pour mettre en pleine écran.
5. Reload la page à chaque fois pour recommencer le jeu si il n'est pas arrivé au bout.
6. Où bien cliquez sur le bouton recommencer à la fin du jeu si il a réussi.

# 4. Déploiement en ligne
1. Faire une connexion à son serveur ftp en allant dans Tools>Deployment>configuration dans Webstorm.
2. Faire un "npm run build" de son projet dans la console.
3. Mettre le fichier index.html + assets du dossier dist dans le bonne endroit du serveur ftp.
4. Mettre les fichiers DB et requestDB dans le serveur ftp et ajustez les lien de index.html.
5. Votre site est en ligne et fonctionne correctement.

# 5. Développement
Pour développer notre jeu nous avons utilisé l'IDE Webstorm.

## 5.1 Constructeur


## 5.2 Messagerie

## 5.3 Base de donnée en cache
