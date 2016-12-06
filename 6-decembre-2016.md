## Participants

- [[ChristopheRobillard]]
- [[Emmanuel Gaillot]]
- [[FrancoisDeMetz]]

## Les nouvelles depuis la dernière fois

- Christophe a soumis du code !
  - … mais Manu ne l'a pas lu…
- Christophe a envie de devenir co-P.O. (assistant du responsable produit)
- Manu a (re)découvert l'art génératif, notamment avec
  [Inconvergent](http://inconvergent.net)


## Les envies du jour

- faire la sieste
- faire des choses avec Docker
  - … et avec Ansible ?
- faire des choses avec [vue.js](http://vuejs.org)
- se faire une séance de ping entre machines


## Ce qui s'est passé

### On se ping les machines

- Ça marche entre Ubuntu et Debian, entre Debian et Mac
  - … mais pas entre Ubuntu et Mac (allez savoir pourquoi)

### Un serveur dans le conteneur

- Une révision de ce qu'on a déjà vu : node.js, `http.createServer`, etc.
  - … et au passage, révision `yarn`
- Dockerisation ! `Dockerfile`, `docker build`, `docker run`
- Puis un autre conteneur docker, depuis lequel on appelle le serveur dans le
  conteneur
  - Un serveur en node.js `docker network create` puis `docker run --network`
    vs. `docker run --link`
- Puis on chaine des conteneurs avec un `|`
  - Attention, on a eu besoin du `-i` avec (le deuxième) `docker run` !



## Ce qu'on retient de la session

- C'est toujours bien d'expérimenter : trouver des exercices assez simples pour
  vérifier qu'on a compris
  - Il y a un savoir-faire à trouver le plus petit cas (avec le moins de
    complexité accidentelle possible) pour pouvoir expérimenter ce qui nous
    intéresse
- Pour celui qui « montre », ne pas pouvoir parler des concepts est frustrant :
  l'impression que la communication est unidirectionnelle. Qu'y a-t-il à
  apprendre pour celui qui montre ?



## D'ici la prochaine fois, on voudrait…

- Autre chose que la cuisine à code :)
- Ajouter des temps régulièrement pour poser les questions… et permettre de
  lever les ambiguïtés.
