## Participants

[[Christophe Robillard]]
[[Emmanuel Gaillot]]
[[Yannick Francois]]

## Ce qu'on prévoit de faire

- construire le [[Triangle De Sierpinski]], approche par le [[Triangle De
  Pascal]]
- en JavaScript, dans TextMate, avec un clavier AZERTY
- dans la [[Cuisine A Code]] pendant 3 rondes, puis exploration libre

## Ce qu'on a fait

Construction du [[Triangle de Sierpinski]], dans la [[Cuisine A Code]]

### Première ronde
- `npm init`
- `npm install --save-dev jasmine-node`
- Barre rouge
- test : première ligne du triangle de Pascal
- `npm test`

### Premier débrief
- J'aime bien ce format. C'est ludique. On fait des phrases sans apprendre la
  grammaire
- J'ai appris à écrire un test avec `jasmine-node`
- J'ai fait le lien entre le script `test` dans `package.json` et la commande
  `npm test`

### Deuxième ronde
- utilistion de `--save` ou `--save-dev`
- `npm run-script toto`
- introduction de la fonction `pascal`
- faire passer le test : première ligne du triangle de Pascal
- test : deuxième ligne du triangle de Pascal
- faire passer ce test

### Deuxième débrief
- Le niveau d'énergie a baissé. Je suis moins concentré. (Signal : des fautes
  de frappe)
- On a écrit du code superflu.
- On a envie d'utiliser `git` pour pouvoir plus facilement revenir en arrière
- Un mystère : quel est le lien entre le `pascal` du `var pascal = require…` et
  celui du `module.exports = pascal` ?

### Troisième ronde
- Retour en arrière : changement de la signature de la fonction `pascal`
- renommage : `pascal` -> `Pascal.triangle`

### Troisième débrief
- Niveau d'énergie ok - mais je suis un peu claqué
- L'histoire du `module.exports` reste un mystère
- Envie d'essayer des variations pour vérifier ce que j'ai compris
- Notion de _premier plan_ et d'_arrière-plan_ : `git` n'est pas le centre de
  focalisation, néanmoins `git` est présent - attention aux messages de commit

### Puis : exploration plus libre

Le code de la session : [207f01](https://github.com/ut7/gymclub/commit/207f0119bbace6319dcd7bc6b89572ef3549f155)

## Ce qu'on a appris
- Comment utiliser Jasmine-Node pour écrire des tests en JavaScript
- Comment programmer en JavaScript en dehors du navigateur, en utilisant
  Node.js - et que Node.js ne veut pas forcément dire « programmer un serveur »
- Comment exposer certaines fonctions d'un module, tout en en conservant
  d'autres privées.

## Ce qui intrigue encore
- quelle forme se cache derrière « j'ai besoin de faire X, mais ça dépend de la taille de la liste » ?

## Pour la prochaine fois

(Par ordre de difficulté croissante, s'arrêter quand ça fait trop mal) :

- Arriver à calculer la 5e ligne du triangle de Pascal
- Arriver à calculer la 5000e ligne du triangle de Pascal
- Arriver à refaire tout le programme jusqu'à ce point
- Refaire le programme jusqu'à ce point dans un autre langage
