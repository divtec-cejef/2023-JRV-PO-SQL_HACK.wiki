Le constructeur fonctionne avec des composants Vue.js qui apparaissent et disparaissent à l'écran au fur et à mesure que l'utilisateur 
construit sa requête SQL

***

## 1. Fonctionnement 
Le constructeur fonctionne grâce à une succession de `v-if` et au `emits` intégrés dans les composants Vue.
Au fur et à mesure que l'utilisateur construit sa requête, celle-ci s'affiche dans un textarea en dessus.

***

## 2. Boutons des 4 requêtes
![Capture d'écran_20231009_125024](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/8edea457-6a20-41aa-b0d9-bef59da79dd6)

Au clic d'un bouton on émet la valeur du bouton (SELECT, DELETE, UPDATE, INSERT) 
![Capture d'écran_20231009_125904](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/df7f1013-f70e-45c0-adfd-e3f854913a8a)

***

## 3. Sélection de la table

## 4. Choix de la condition

## 5. Choix de la propriété pour la condition

## 6. Saisie de la condition
