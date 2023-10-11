La messagerie permet à l'utilisateur d'interagir avec le voleur virtuel (John Doe) et de lui envoyer des messages.
Il faut envoyer les bons messages pour passer à l'étape suivante. <br>


# 1. Fonctionnement
Quand l'utilisateur envoie un message, une fonction test si le message est correct et s'il peut passer à l'étape suivante  mais ce message dépend de l'ID spécifié. 

# 2. Message 
Les messages sont stockés dans un tableau sous la forme suivante : 
``` JavaScript
const messagesVoleur = ref([
  { text: "Parfait, c'est bien le bon mot de passe.", id: 3, isSent: false },
  { text: "Sérieux, qu'est-ce que tu as fait ? Tu veux vraiment que je finisse par me faire arrêter ? Donne-moi le bon code maintenant, sinon je vais me faire arrêter par la police.", id: 4, isSent: false },
  { text: "Pour commencer, Sélectionne le propriétaire de la tesla de couleur noire", id: 5, isSent: false },
  { text: "Donne-moi le propriétaire.", id: 6, isSent: false },
  { text: "Parfait, c'est bien la bonne personne.", id: 7, isSent: false },
  { text: "Absolument pas, je le connais.", id: 8, isSent: false },
  { text: "Donne-moi son ID", id: 9, isSent: false },
  { text: "Excellent, c'est le bon", id: 10, isSent: false },
  { text: "Tu as besoin de lunettes, mon pauvre ami. Allez donne moi le bon.", id: 11, isSent: false },
  { text: "Maintenant tu dois modifier le propriétaire de cette voiture", id: 12, isSent: false },
  { text: 'Mets-la au nom de "John Doe"', id: 13, isSent: false },
  { text: 'Et envoie "OK" quand tu as modifié le propriétaire', id: 14, isSent: false },
  { text: "Excellent, tu as bien réussi. Maintenant je peux m'en aller avec.", id: 15, isSent: false },
  { text: "Si j'essaie de partir avec ça va mal finir. Alors, ne joue pas au malin et change de propriétaire.", id: 16, isSent: false },
  { text: "En partant, j'ai voler une batterie.", id: 17, isSent: false },
  { text: "Alors, débrouille toi pour supprimer la batterie de la base de données", id: 18, isSent: false },
  { text: 'Et envoie "OK" quand tu as supprimé la batterie', id: 19, isSent: false },
  { text: "T'es le meilleur hackeur de tout mon répertoire Whatsapp !", id: 20, isSent: false },
  { text: "T'es le plus nul hackeur de tout mon répertoire Whatsapp !", id: 21, isSent: false },
]);
```


Chaque message contient un ID qui servira à changer de texte lorsque l'on passe à une prochaine étape.


1. L'utilisateur doit envoyer le bon message à chaque étape
1. En cas d'erreur on fait défiler un message vers le bas qui dit que l'utilisateur s'est trompé
1. S'il envoie le bon message alors on fait défiler un message qui dit que c'est juste et on passe à l'étape suivante 

***

# 3. Code

3.1 La fonction `VerifEtapeEnCours()` est une fonction qui vérifie s'il on envoie le bon message au bon moment dès qu'il insert un message.

``` JavaScript
/**
 * Verifie l'étape en cours et repond en fonction de l'étape
 * @param newMessageText Text écrit par l'utilisateur
 */
function VerifEtapeEnCours(newMessageText) {

//Verification date de naissance
  if (etape.value === 1) {
    if (newMessageText === '1986-04-26' || newMessageText === '26-04-1986') {
      //on ajoute un message après 1,5 seconde
      EnvoyerMessAvecTiming(1500, 0);
      // Passage à l'étape suivante
      etape.value = etape.value + 1;

      // Ajout d'autre message en plusieur timing
      EnvoyerMessAvecTiming(2500, 2);
      EnvoyerMessAvecTiming(3500, 3);
      scrollToBottom(3510);
    } else {
      // Si la date n'est correcte, on ajoute un message différent après 1,5 seconde
      EnvoyerMessAvecTiming(1500, 1);
      // Fait défiler vers le bas après 1,51 secondes
      scrollToBottom(1510);
    }

    //verification REJOME VIRAL
  } else if (etape.value === 2) {
    if (newMessageText.toLowerCase() === 'rejome viral') {
      // Si le nom est juste, on ajoute un message
      EnvoyerMessAvecTiming(1500, 4);
      scrollToBottom(1510);

      // Passage à l'étape suivante
      etape.value = etape.value + 1;

      // Ajout d'un autre message
      EnvoyerMessAvecTiming(2500, 6);
      scrollToBottom(2510);

    } else {
      // Si le nom est faux, on ajoute un message différent
      EnvoyerMessAvecTiming(1500, 5);
      scrollToBottom(1510);
    }


    //Verification de l'id de rejome viral
  } else if (etape.value === 3) {
    TrouveIDProprietaire().then((idDupont) => {
      if (newMessageText.toString() === (idDupont + 1).toString()) {
        EnvoyerMessAvecTiming(1500, 7);
        scrollToBottom(1510);
        EnvoyerMessAvecTiming(2500, 9);
        scrollToBottom(2510);
        EnvoyerMessAvecTiming(3000, 10);
        scrollToBottom(3010);
        EnvoyerMessAvecTiming(3500, 11);
        scrollToBottom(3510);
        etape.value = etape.value + 1;
      } else {
        // Si le message n'est pas "OK", on ajoute un message différent après 1,5 seconde
        EnvoyerMessAvecTiming(1500, 8);
        scrollToBottom(1510);
      }
    })

    //Verification si la modication a eu lieu et si elle est juste
  }else if (etape.value === 4) {

    if (newMessageText.toLowerCase() === 'ok') {
      TrouveIDProprietaire().then((idDupont) => {
        OuvrirBaseDonnes("tb_voiture").then((data) => {
          if (data[idDupont].proprietaire === "John Doe") {
            EnvoyerMessAvecTiming(1500, 12);
            scrollToBottom(1510);
            etape.value = etape.value + 1;
            setTimeout(() => {
              emits('cinematiqueFin', true);
              EnvoyerMessAvecTiming(3000, 14);
              EnvoyerMessAvecTiming(3000, 15);
              EnvoyerMessAvecTiming(3000, 16);
              scrollToBottom(3010);
            }, 3500);
            scrollToBottom(2510);
          } else {
            EnvoyerMessAvecTiming(1500, 13);
            scrollToBottom(1510);
          }
        })
      })
    }else{
      EnvoyerMessAvecTiming(1500, 13);
      scrollToBottom(1510);
    }


    //2eme Niveau et verifie si la supression est faites
  }else if (etape.value === 5) {

    if (newMessageText.toLowerCase() === 'ok') {
      OuvrirBaseDonnes("tb_materiel").then((data) => {
        // faire attention à prendre le matériel de l'id + 1 
        // (batterie = 17 et chalumeau = 18 donc on prend 18 pour avoir batterie
        if (data[16].nom_materiel === "Chalumeau") {
          EnvoyerMessAvecTiming(1500, 17);
          scrollToBottom(1510);
          etape.value = etape.value + 1;
          setTimeout(() => {
            emits("cinematiqueFinNiv2", true);
          }, 3000);
        }else{
          EnvoyerMessAvecTiming(1500, 18);
          scrollToBottom(1510);
        }
      })
    }else{
      EnvoyerMessAvecTiming(1500, 18);
      scrollToBottom(1510);
    }
  }
}
```

3.2 La fonction `sendMessage()` permet d'envoyer d'insérer le message saisie dans la zone de message du téléphone
``` JavaScript
/**
 * Envoie le message et l'ajoute dans l'écran de message
 * @param newMessageText Text du message que l'utilisateur à écrits
 */
function sendMessage(newMessageText) {
  const newMessage = {
    text: newMessageText,
    id: messages.value.length + 1,
    isSent: true,

  };

  messages.value.push(newMessage);
  setTimeout(() => {
    scrollToBottom();
  }, 10);
  VerifEtapeEnCours(newMessageText);
}
```
[Accéder au composant vue de la messagerie](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/chatBox/ComponentsMessagerie.vue)

 