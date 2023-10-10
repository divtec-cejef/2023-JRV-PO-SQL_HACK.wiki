La messagerie permet à l'utilisateur d'interagir avec le voleur virtuel (John Doe) et de lui envoyer des messages.
Il faut envoyer les bons messages pour passer à l'étape suivante.

# Fonctionnement

La fonction `VerifEtapeEnCours()` est une fonction qui vérifie s'il on envoie le bon message au bon moment.

## Message 
Les messages sont stockés dans un tableau sous la forme suivante : 
![Capture d'écran_20231010_081631](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/e51ac660-084f-48b0-8f4b-bbd046c016ed)

Chaque message contient un ID qui servira à changer de texte lorsque l'on passe à une prochaine étape.


1. L'utilisateur doit envoyer le bon message à chaque étape
1. En cas d'erreur on fait défiler un message vers le bas qui dit que l'utilisateur s'est trompé
1. S'il envoie le bon message alors on fait défiler un message qui dit que c'est juste et on passe à l'étape suivante 

 