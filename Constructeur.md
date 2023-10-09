Le constructeur fonctionne avec des composants Vue.js qui apparaissent et disparaissent à l'écran au fur et à mesure que l'utilisateur 
construit sa requête SQL

## Fonctionnement 
Le constructeur fonctionne grâce à une succession de `v-if` et au `emits` intégrés dans les composants Vue.
Au fur et à mesure que l'utilisateur construit sa requête, celle-ci s'affiche dans un textarea en dessus.

## Boutons des 4 requêtes
**> <template>**
**>   <div class="page1">**
**>       <button @click="addSelectToQuery(1)" class="btn1">Sélectionner</button>**
**>       <button @click="addSelectToQuery(2)" class="btn2">Modifier</button>**
**>       <button @click="addSelectToQuery(3)" class="btn3">Ajouter</button>**
**>       <button @click="addSelectToQuery(4)" class="btn4">Supprimer</button>**
**>   </div>**
**> </template>**


## Sélection de la table
## Choix de la condition
## Choix de la propriété pour la condition
## Saisie de la condition
