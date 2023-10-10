![Capture d'écran_20231009_140519](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/3068dc7a-a3dc-4910-b8f0-988dd838ad6a)

[Accéder au composant vue du constructeur ](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-4-bouton.vue)
***

# 1. Fonctionnement 
Le constructeur fonctionne grâce à une succession de `v-if` et au `emits` intégrés dans les composants Vue.
Au fur et à mesure que l'utilisateur clique sur les composants, la chaine de caractère de la requête SQL s'écrit dans le textarea situé en bas du constructeur. 

Le composant fonctionne grâce à environ 2 variables : `commande_selectionnee` et `constructeurActuel`

`commande_selectionnee` : contient le numéro de la commande séléctionnée (SELECT = 1, UPDATE = 2, INSERT = 3 et DELETE = 4). 

`constructeurActuel` : int qui contient le numéro du constructeur dans l'ordre suivant : 

1. Choix de la commande
1. Choix de la table
1. Choix du filtre
1. Choix de la propriété
1. Validation


***

# 2. Boutons des 4 requêtes
2.1 Lorsque l'on clique sur un des 4 boutons celui-ci exécute une fonction qui émet la valeur du bouton convertit en chaîne de caractère string (SELECT, UPDATE, DELETE, INSERT)

2.2 Lorsque l'on clique sur un des 4 boutons la fonction `addSelectToQuery` convertit le nombre en chaine de caractère et émet la commande sélectionnée 

[Accéder au composant vue des 4 boutons ](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-4-bouton.vue)
***

# 3. Sélection de la table
3.1 Lorsque l'on clique sur une table, une fonction émet la table sélectionnée au composant `constructeur.vue` <br>
[Accéder au composant vue de la sélection de la table](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-table-et-propriete.vue)

***

# 4. Choix de la condition
4.1 L'utilisateur à la choix de continuer sans ajouter de filtre ou alors d'ajouter un filtre (WHERE) <br>
4.2 Lorsque l'on clique sur le bouton `Ajouter un filtre + `, une fonction émet la valeur `true` au `constructeur.vue` ce qui veut dire que dans la requête il y aura une condition <br>
4.3 La chaîne de caractère ` WHERE ` s'écrit alors dans le textarea <br>
[Accéder au composant vue pour le filtre](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-condition.vue)

***

# 5. Choix de la propriété de la table pour la condition
5.1 Arrivé à cette étape on doit choisir la propriété de la table qui servira de condition à la requête <br>
5.2 Lorsque l'on clique sur une propriété, la chaîne de caractère de cette propriété est émise au `constructeur.vue`, celle-ci est écrit dans le textarea du constructeur et on passe à la saisie de la condition <br>

[Accéder au composant vue du choix de la propriété pour la condition ](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-4-bouton.vue)
***

# 6. Saisie de la condition

6.1 Lorsque l'on valide la saisie dans l'input, une fonction test si la saisie est bien valide et ne fera pas planter la base de données en cache

[Accéder au composant vue de la saisie de la condition](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur.vue)
*** 

# 7. Bouton recommencer
7.1 Lorsque l'on clique sur le bouton recommencer, les variables `constructeurActuel` et `commande_selectionnee` reviennent à 0 <br>
7.2 Le textarea s'efface complétement <br>
7.3 Le tableau qui contient la requête pour le bouton retour s'efface également <br>
[Accéder au code du bouton recommencer ](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur.vue)

***

# 8. Bouton retour

Le bouton retour permet de retourner au constructeur actuel précédent et de changer le contenu du textarea avec l'ancienne chaine de caractère de la requête.

7.1 Dès que l'on incrémente la variable `constructeurActuel` on ajoute le contenu de la requête dans un tableau

7.2 Quand on clique sur le bouton retour, le textarea prend le contenu du tableau avec la requête précédente et décrémente la variable `constructeurActuel`
[Accéder au code du bouton retour ](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur.vue)
