## Participants

- [[Francois De Metz]]
- [[Emmanuel Gaillot]]
- [[Clement Morisset]]


## Les nouvelles depuis la dernière fois

- Bug ASCII Dots corrigé !
- Avancée dans les half-adders et les full-adders


## Les envies du jour

- Faire de l'art avec ASCII Dots
- Un programme qui génère un programme ASCII Dots… à partir d'un programme ASCII Dots


## Ce qui s'est passé

- Clément prend AsciiDots en main
  - installation docker
  - faire tourner le programme d'exemple (afficher "Hello World")
  - faire un premier programme (afficher "Bonjour")
    - une fée d'apprentissage ! Le mode debug ne s'affiche pas en couleurs !
    - … C'est lié aux réglages de couleurs du terminal
  - Un programme avec une branche
    - une fée d'apprentissage ! Comprendre que tout ne s'affiche pas à cause du `&`
    - On vérifie qu'on comprend que `&` est l'équivalent de `exit` en Ruby
      - … et on apprend au passage qu'on peut « attraper » le `exit` et continuer l'exécution du programme avec un `rescue SystemExit`
  - Un programme avec une boucle
- On écrit un « pomodoro visuel »
  - D'abord, arriver à faire faire un tour à un point
  - (puis faire une pause…)
  - On se rend compte que le problème de dessiner un cercle pour ASCII Dots est trop dur. Finalement, on part sur un circuit carré.
  - Implémenter un compteur
  - Implémenter le comparateur
  - Implémenter le branchement conditionnel
  - Afficher "PAUSE" et remettre le compteur à zéro
  - Faire tenir le mécanisme « à l'intérieur »
    - problème des chemins qui se croisent !
    - problème des chemins qui ont des temps de cycle différents !
    - Une deuxième version « optimisée »


## Ce qu'on retient de la session

- On a appris à programmer en AsciiDots
- Difficulté de passer du dessin (au tableau) à l'implémentation (à l'écran)
- Difficultés liées au langage (notamment concernant l'opérateur `~`)
- Autant de temps passé à mettre le code au point qu'à l'optimiser
  - lien avec implémentation / remaniement ?
- On a essayé différentes approches (notamment pour afficher le mot "PAUSE")
- C'est bien d'avoir plusieurs paires d'yeux pour débugguer
  - lien avec le temps passé pour comprendre une erreur ?
- Correspondance intéressante entre occupation de l'espace / rapidité d'exécution
  - « quand tu enlèves du code, il va plus vite »


## D'ici la prochaine fois, on voudrait / pourrait…

- rendre le carré plus rond
- implémenter un début de pause / fin de pause
