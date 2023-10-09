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
3.1 Lorsque l'on clique sur une table, une fonction émet au composant `constructeur.vue` la table sélectionnée
[Accéder au composant vue des 4 boutons ](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/pages/constructeur/constructeur-table-et-propriete.vue)

# 4. Choix de la condition
4.1 L'utilisateur à la choix de continuer sans ajouter de filtre ou alors d'ajouter un filtre (WHERE) 4.2 Lorsque l'on clique sur le bouton `Ajouter un filtre + `, une fonction émet la valeur `true` au `constructeur.vue` ce qui veut dire que la condition a été choisie.
4.3 La chaîne de caractère ` WHERE ` s'écrit alors dans le textarea
asdasd
sad
sad
sa
dsa
sada
# 5. Choix de la propriété de la table pour la condition

# 6. Saisie de la condition
