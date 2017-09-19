## Participants

- [[Francois De Metz]]
- [[Emmanuel Gaillot]]


## Les nouvelles depuis la dernière fois

- Pas mal de Vue.js, pas mal d'Open Source… Mais rien de bien neuf.
- De la colère contre les libs JavaScript, qui ne marchent pas.
- De la satisfaction à réparer les choses cassées.
- Pas tant de code que ça… mais d'autres activités estivales.
  - et notamment de l'électronique


## Les envies du jour

- Changer de l'ordinaire
  - apprendre Haskell ?
  - bricoler avec Ascii Dots ?


## Ce qui s'est passé

### Prise en main de Ascii Dots

- Exécution des samples
- Lecture des « bibliothèques »
- Remaniement de `2darray.dots`

### Écriture d'un framework TDD

- Écrire un programme qui affiche `OK` quand les deux valeurs d'entrée sont
  égales
  - anomalie ! `dot cannot determine location x: 3, y: 5`
  - On lit le code, et on comprend qu'il faut obligatoirement un `-` entre le
    `.` et le `#`
- Écrire un programme qui affiche `KO`
- Extraire la fonction `assertEqual`
  - Des soucis pour comprendre comment déclarer l'API (ancienne notation vs.
    nouvelle)
  - Un pas en arrière : utiliser la fonction avec les _warps_ depuis le même
    fichier
  - Boucle infinie : on vérifie qu'on « rentre » dans l'exécution en affichant
    un texte à l'écran. Validé. Débuggage graphique. On vérifie qu'on ne
    comprend pas comment ça marche. Un troupeau de fées arrive…
  - Un pas en arrière : faire une lib minimale (Hello World) et l'appeler
    depuis un programme tiers.
  - Éclair de compréhension : les variables doivent conserver la direction dans
    laquelle elles sont appelées !…
- Implémentation d'un « semi-additionneur »
  - Remaniement : réduire la duplication
    - problème : comment enchaîner l'appel des tests ? On manque de pattes !…
      - on ajoute une troisième patte à notre assert_equal : pour continuer
        l'exécution
      - … mais ça crashe : on commence à lire le code Python, à ajouter des
        traces…
      - on finit par comparer avec la version qui marchait. Seul changement :
        on a ajouté un « dot » dans la librairie…
      - … et effectivement, quand on le supprime, ça ne crashe plus.
  - On avance… et on remarque que l'implem est encore plus bugguée que prévue :
    `[&]` (opérateur AND) est interprété comme `&` (fin de programme)


## Ce qu'on retient de la session

- C'est rigolo, mais c'est dur de programmer avec un nouveau langage buggué.
  - c'était une bonne idée d'en rire, plutôt que de s'énerver
- On a bien défriché en trois heures.
  - Binômer, ça aide à garder la motivation.
  - S'appuyer sur ce qui a déjà marché (dans les exemples, dans nos essais, …)
- Le réflexe « on s'est trompés, ce n'est pas la lib qui est bugguée » nous a
  piégés ;)
  - Le moment où on change d'avis sur le sujet est compliqué. Quand est-ce
    qu'on arrête d'avoir confiance dans la doc / le code / etc. ?
  - … et c'est dur de continuer à coder quand on n'a plus confiance !
    (notamment quand on constate que les exemples de la doc ne fonctionnent
    pas)

## D'ici la prochaine fois, on voudrait / pourrait…

- Soumettre des patches de correction :)
