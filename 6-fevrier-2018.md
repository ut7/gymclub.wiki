## Participants

- [[Francois De Metz]]
- [[Emmanuel Gaillot]]
- [[Remy Maucourt]]
- [[Clement Morisset]]


## Les nouvelles depuis la dernière fois

- J'ai refait du Elixir / Phoenix pour un projet perso
  - Pas compris grand'chose à Phoenix
- Je suis à la fin d'un gros projet en Rails dont je suis très content
  - Bonne couverture de tests
  - Rapidité d'exécution des tests
  - On m'a laissé faire du mieux que je pouvais, et ça a donné un projet qui
    sert d'exemple dans le reste de la boîte
- J'ai poursuivi mon projet de Gem (conversion de phrases masculin -> féminin)
- Je lutte contre la duplication dans les tests (shared contexts / shared
  examples / custom matchers dans RSpec)
- J'ai réussi à faire un latch avec des portes non-et


## Les envies du jour

- Explorer le code d'une back-door
  - dégager une méthode pour la « décoder » (comprendre du code obscurci)
- Programmer un objet en OpenSCAD
- Explorer les pratiques de test JavaScript


## Ce qui s'est passé

- Exploration du code de back-door (en PHP)
  - lancer un REPL (`php -a`)
  - formater le code
  - `chr`
  - `substring`
  - `explode`
  - Problème : l'évaluation dans le REPL renvoie un tableau vide
    - cause : le `substring` renvoie une chaîne vide
    - cause : la chaîne est trop courte
      - pourquoi ? La chaîne qu'on a récupéré est-elle la bonne ?
      - La longueur de la chaîne est différente dans emacs et dans le REPL
      - Du progrès : lors du copier-coller dans le REPL, on perd les espaces
        multiples / tabs etc.
      - Du progrès (bis) : le copier-coller dans le zsh de la machine hôte
        fonctionne, mais ne fonctionne pas dans bash du conteneur
      - Ça y est on comprend : quand on essaie de copier-coller une tab, bash
        l'interprète comme une tentative d'autocomplétion… Qu'est-ce qu'on se
        marre :)
    - le REPL PHP pose le même problème : le caractère tab est compris comme
      une tentative d'autocomplétion
    - Du coup, on tente d'exécuter un bout du code, et de faire une sortie
      écran
  - étape suivante : comprendre l'intérieur de la boucle
  - exploration de `create_function`
    - piège des simple cotes vs. doubles cotes
  - … puis évaluation du payload
  - Bienvenue au niveau 2 ! :)
    - indice avec le `eval`… de l'importance de faire ces bêtises dans un
      conteneur (à un moment où du code arbitraire est exécuté)
    - Oups. Le `eval` fait qu'on a besoin de garder les noms des variables du
      niveau précédent
  - Bienvenue au niveau 3 ! :)
  - Bienvenue au niveau 4 ! :)
    - Mais qu'est cet opérateur `^` ?
    - … C'est un XOR
    - Tiens, pour une fois ça n'a pas de sens… Est-ce qu'on s'est trompés ?
      - (Finalement, en regardant le
        [corrigé](https://github.com/francois2metz/seliweb/issues/1), on
        apprendra que non)
  - … Et on s'arrête là, faute de temps


## Ce qu'on retient de la session

- On s'est bien marrés
- Un peu de déception de ne pas aller jusqu'au bout
- Excellent exercice de lecture
  - … avec du code délibérément obscurci pour de « bonnes » raisons
- Même en ne connaissant pas PHP, on a réussi à s'en sortir (merci devdocs.io)
- On a appris les mécanismes de création de fonction à la volée et d'appel
  dynamique de fonctions en PHP


## D'ici la prochaine fois, on voudrait / pourrait…

- préparer un exercice de programmation OpenSCAD
