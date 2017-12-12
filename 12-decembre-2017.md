## Participants

- [[Francois De Metz]]
- [[Emmanuel Gaillot]]
- [[Clement Morisset]]


## Les nouvelles depuis la dernière fois

- « J'ai créé ma première gem Ruby »
- « J'ai créé ma première association d'intérêt général »
- « J'ai fait un convertisseur Markdown -> Prismic »
- « Je regarde LocaleApp (comme solution pour laisser le client gérer le contenu) »


## Les envies du jour

- Faire un convertisseur Prismic -> Markdown (en Ruby)
  - … Et donc : en apprendre plus sur Prismic (comment s'en servir au quotidien)
- Formatter du texte (non-trusté) en HTML (en Vue.js — ou pas)
- Creuser la question des performances d'Elixir (vs. Ruby)


## Ce qui s'est passé

Convertisseur Prismic -> Markdown :
- Implémenter un analyseur syntaxique
  - Premier test : arriver à s'insérer dans l'existant (Prismic `[]` -> Markdown `""`)
    - Déclarer une classe `Kramdown::Parser::Prismic`
    - déclarer une méthode `Kramdown::Parser::Prismic#parse`
    - indiquer que l'encoding est `utf-8` : `@root.options[:encoding] == 'utf-8'`
      - attention, comme on passe un tableau en entrée, il n'y a pas d'envoding par défaut
  - Deuxième test : Titre 1er niveau
    - déclarer le type : `@root.children << Kramdown::Element.new(:header, nil, nil, {level: 1})
    - déclarer le contenu texte
      - quelques patouilles, avant de trouver qu'il faut ajouter un élément enfant à l'élément header.
  - Troisième test : Titre 2e niveau
    - dupliquer le code
    - nettoyer
      - on révise les structures `case… when…` en Ruby
      - on regarde comment utiliser `when /heading([1-6])/` et récupérer la valeur correspondante (avec `$1`)
      - on vérifie la portée de `$1` (portée sur la fonction)
  - Quatrième test : Des italliques dans le titre
    - cas simple : un seul span
    - on regarde le cas plus compliqué : un span avec un span imbriqué (ex. `*T**h**is* is something.`)
      - … c'est bien moins trivial ! On regarde comment implémenter une pile…
      - … puis on arrête, faute de temps.


## Ce qu'on retient de la session

- Un problème simple (comme souvent) peut cacher un problème beaucoup plus complexe
  - … et il y a un certain plaisir (d'apprentissage) derrière ça ;)
- On a trouvé un « cas réel » où il faut bosser l'algorithmique pour le résoudre correctement
  - … mais n'est-ce pas le cas à chaque fois qu'on veut écrire / améliorer une bibliothèque ?
- Ça aide quand on va regarder le code existant
  - … notamment pour voir comment les autres ont géré les spans
- La solution est dans la doc
  - … et le code, c'est de la doc
  - … il n'y a « que » à trouver où sont les indices :)
- Moment intéressant entre ceux qui « connaissent la suite » et ceux qui se
  contentent de l'implémentation naïve (qui ne va pas tenir jusqu'au test
  suivant)
- Problème intéressant, car il encourage rapidement à écrire du code complexe.
  Effort à maintenir le code dans un état gérable.

## D'ici la prochaine fois, on voudrait / pourrait…

- Prendre des vacances ;)
- Regarder de plus près Kramdown
