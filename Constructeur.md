![Capture d'écran_20231009_140519](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/3068dc7a-a3dc-4910-b8f0-988dd838ad6a)

[Accéder au composant vue du constructeur ](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-4-bouton.vue)
***

# 1. Fonctionnement 
Le constructeur fonctionne grâce à une succession de `v-if` et au `emits` intégrés dans les composants Vue.
Au fur et à mesure que l'utilisateur clique sur les composants, la chaine de caractère de la requête SQL s'écrit dans le textarea situé en bas du constructeur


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
![Capture d'écran_20231009_140046](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/affea125-2e37-4a50-9b6d-5e6b2401f521)

6.1 Lorsque l'on valide la saisie dans l'input, une fonction test si la saisie est bien valide et ne fera pas planter la base de données en cache

[Accéder au composant vue de la saisie de la condition](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-4-bouton.vue)
*** 

# 7. Bouton recommencer
7.1 

