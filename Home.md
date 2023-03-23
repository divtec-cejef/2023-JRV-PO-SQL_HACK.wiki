# Description
Créer un jeu sous forme d'escape game pour sensibiliser les visiteurs à la programmation SQL.
L'escape game se déroulera dans une pièce qui représente un garage.
Le but étant de sortir de ce garage avec la voiture qui s'y trouve. Pour ce faire, il faut trouver et récupérer la clé de la voiture en utilisant des requêtes SQL.
Des petites bulles de message apparaîtront en tant voulu pour apporter de l'aide aux visiteurs.
# Déroulement
1. Le visiteur se trouve dans la pièce.
2. 1er message : Chercher le coffre-fort derrière le poster.
   * Chercher le coffre-fort et s'y rend.
   * Lorsqu'il a trouvé, la vue change à la 1ère personne.
3. 2ème message : Le poster est trop haut, créer un objet.
   * Créer un objet pour atteindre le poster. --> CREATE
   * Ajouter l'objet en dessous du poster. --> INSERT
   * Retirer le poster pour visualiser le coffre. --> DELETE
4. 3ème message : Trouver le mot de passe pour ouvrir le coffre-fort.
   * Résoudre une petite énigme qui permet de trouver le mot de passe.
   * Modifier le mot de passe du coffre-fort. --> UPDATE
   * Le coffre s'ouvre, récupérer la clé qui se trouve à l'intérieur. --> SELECT
5. 4ème message : Aller ouvrir la voiture avec la clé.
   * La vue change en une vue de dessus.
   * Se rendre à la voiture.
   * La vue change à la 1ère personne.
   * Insérer la clé dans la voiture. --> Insert
6. 5ème message : Bravo ! vous avez réussi en X temps.

