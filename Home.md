# 1. Description
Créer un jeu où le visiteur aura le rôle d'un hacker. Il doit aider son ami qui est voleur à voler une voiture dans un garage. Pour ce faire, le hacker a à disposition la base de données du garage. Le voleur va lui demander par message des informations que le hacker va récupérer en utilisant des requêtes SQL.

# 2. Déroulement du jeu
## 2.1 Niveau 1
1. Le voleur demande de trouver le mot de passe de l'alarme à l'aide de la date de naissance du patron.
   - Le hackeur construit la requête pour trouver le mot de passe : SELECT * FROM personne WHERE nom = 'Dupont';
2. Le voleur demande de trouver le propriétaire et l'ID de la tesla noire qui se trouve dans le garage.
   - Le hackeur construit la requête pour trouver le propriétaire et l'ID : SELECT * FROM voiture WHERE marque = 'Tesla';
3. Le voleur demande de modifier le propriétaire de cette tesla noire à l'aide de son ID.
   - Le hackeur construit la requête pour modifier le propriétaire : UPDATE voiture SET propriétaire = 'John Doe' WHERE idVoiture = 'id_trouvé';
## 2.2 Niveau 2
1. Le voleur a aussi volé une batterie lorsqu'il est parti, il faut la supprimer de la base de données.
   - Le hackeur doit faire 2 requêtes : SELECT * FROM materiel WHERE nom_materiel = 'Batterie'; | DELETE FROM materiel WHERE idMateriel = 'id_trouvé';

https://www.figma.com/file/SZORksf3EcdOOp5a41aD89/SQL-Hack?node-id=0%3A1&t=YCmynZo5SRfoEHFU-1

# 4. Développement
Pour développer notre jeu nous avons utilisé l'IDE Webstorm.

## 4.1 Constructeur


## 4.2 Messagerie

## 4.3 Base de donnée en cache
