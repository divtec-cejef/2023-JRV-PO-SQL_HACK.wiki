La messagerie permet à l'utilisateur d'interagir avec le voleur virtuel (John Doe) et de lui envoyer des messages.
Il faut envoyer les bons messages pour passer à l'étape suivante.

# Fonctionnement
Quand l'utilisateur envoie un message, une fonction test si le message est correct et s'il peut passer à l'étape suivante  mais ce message dépend de l'ID spécifié. 

## Message 
Les messages sont stockés dans un tableau sous la forme suivante : 
![Capture d'écran_20231010_081631](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/assets/94681785/e51ac660-084f-48b0-8f4b-bbd046c016ed)

Chaque message contient un ID qui servira à changer de texte lorsque l'on passe à une prochaine étape.


1. L'utilisateur doit envoyer le bon message à chaque étape
1. En cas d'erreur on fait défiler un message vers le bas qui dit que l'utilisateur s'est trompé
1. S'il envoie le bon message alors on fait défiler un message qui dit que c'est juste et on passe à l'étape suivante 


# Code de la messagerie

La fonction `VerifEtapeEnCours()` est une fonction qui vérifie s'il on envoie le bon message au bon moment dès qu'il insert un message. (enter ou bouton envoyer)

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

[Accéder au composant vue de la messagerie](https://github.com/divtec-cejef/2023-JRV-PO-SQL_HACK/blob/Master/vue-app/src/chatBox/ComponentsMessagerie.vue)

 