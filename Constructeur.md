Le constructeur fonctionne avec des composants Vue.js qui apparaissent et disparaissent à l'écran au fur et à mesure que l'utilisateur 
construit sa requête SQL

***

# 1. Fonctionnement 
Le constructeur fonctionne grâce à une succession de `v-if` et au `emits` intégrés dans les composants Vue.
Au fur et à mesure que l'utilisateur construit sa requête, celle-ci s'affiche dans un textarea en dessus.

***

# 2. Boutons des 4 requêtes
2.1 Lorsque l'on clique sur un des 4 boutons celui-ci exécute une fonction qui émet la valeur du bouton convertit en chaîne de caractère string (SELECT, UPDATE, DELETE, INSERT)

![Capture d'écran_20231009_125024](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/57ce1266-e9b4-437b-8e75-7b53f318684b)

2.2 Lorsque l'on clique sur un des 4 boutons la fonction `addSelectToQuery` convertit le nombre en chaine de caractère et émet la commande sélectionnée
![Capture d'écran_20231009_125904](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/e9d2e769-1319-4eda-b383-99a21ec9b0aa)

[Accéder au composant vue des 4 boutons ](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-4-bouton.vue)
***

# 3. Sélection de la table
3.1 Lorsque l'on clique sur une table, une fonction émet la table sélectionnée au composant `constructeur.vue` <br>
[Accéder au composant vue de la sélection des tables](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-table-et-propriete.vue)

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


***

# 6. Saisie de la condition
![Capture d'écran_20231009_140046](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/affea125-2e37-4a50-9b6d-5e6b2401f521)

6.1 Lorsque l'on valide la saisie dans l'input, une fonction test si la saisie est bien valide et ne fera pas planter la base de données en cache
