## Participants

[[Simon Droux]]  
[[Yannick Francois]]  
[[Emmanuel Gaillot]]  
[[Christophe Robillard]]  

[]()

## Les dernières nouvelles

- Des contraintes domestiques, pas beaucoup de temps consacré aux devoirs… mais
  on culpabilise (un petit peu) donc ça va.
- Résolution remplie : « j'ai cherché un mi-temps intéressant… et ça existe. »
- Découverte de Backbone.js : des interrogations sur la gestion des layouts.
- /ut7 a démarré la formation en alternance ! Des personnes en plus au Gym Club
  !
- Redémarrage des Codelabs, à la Cordée (chaperonnés par paris.rb, mais on peut
  coder aussi en Cobol ou en Elm) (ou en Forth).
- Tiens, il y a un [meetup Rust à Paris](http://www.meetup.com/Rust-Paris/)
- en incubation : un format d'apprentissage basé sur la programmation de
  microservices


## Ce qu'on prévoit de faire

- Simon montre à tout le monde comment on écrit un test en Jasmine
- Christophe montre à Simon comment programmer un convertisseur de numération
  arabe en numération romaine (en Ruby)
- Yannick montre du HTML / CSS à Christophe et Simon


## Ce qu'on a fait

### Écrire un test en Jasmine

- Attention à bien écrire le test dans le bon répertoire (ex. `spec/`)
- Commandes Vim : `<CTRL> + A`, `<CTRL> + X`, `.`

### Dans la Cuisine à code : conversion numération arabe en romaine

1er round :
- `1` en `"I"`
- `5` en `"V"`
  - commande Vim : `==`
- `6` en `"VI"`
  - c'est une séquence contre-intuitive : combiner ce qu'on a déjà plutôt que
    de suivre l'ordre naturel des nombres

1er débrief :
- Christophe : « j'ai essayé de faire des pas très très petits. »
- Un pas peut être de bonne taille à un moment du déroulé de l'exercice, et
  plus petit / plus grand à un autre moment.
- Simon : « je me demande comment on va faire ensuite pour faire des additions
  sur des caractères (`V` et `I`)

2e round :
- Nettoyage : `if (arabe === 6)` en `if (arabe > 5)`
- `2` en `"II"`
- (Tentative de) nettoyage
  - … mais c'est déjà la fin du round :^)

Débrief du 2e round :
- Christophe : « je me demande si le _fake_ `II` était de la bonne taille ou
  pas. »
- Simon : « c'était de la bonne taille, car le _fake_, _a posteriori_,
  m'explique ce qu'on a tenté de généraliser avec `6` en `VI`. »

### Dans la cuisine (2e partie) : Du HTML et du CSS

1er round :

- Une page HTML statique.
- Un titre par section.
  - Commande Vim : `dit`

Débrief 1er round :
- Yannick : « c'est allé super vite »
- Simon : « j'aime pas HTML ; je ne comprends pas pourquoi à chaque fois il
  faut décrire la structure du document. Pourquoi ils n'ont pas trouvé un moyen
  plus simple que d'utiliser des balises ? »
- Christophe : « un peu des révisions de la dernière fois ; je n'ai pas appris
  beaucoup de choses (hormis sur Vim et sur Tmux) »
- Manu : « je n'ai pas compris ce qu'on cherchait à faire avec les `<section>`.
  Et puis « comme le temps presse, j'ai envie d'optimiser les séquences Vim. »
- Sur la position des uns et des autres dans la cuisine : Yannick / Simon /
  Christophe / Manu. Pour Simon, « c'est la bonne séquence. Ça m'aide à
  comprendre ce qui se passe. »

## Ce qu'on a (ré)appris aujourd'hui

- Christophe : « je me suis autorisé à tester des syntaxes dans un langage que
  je ne maîtrise pas sans chercher dans la doc d'abord — et c'était bien ;^) »
  (intérêt de coder plutôt que de lire de la doc). « TDD, ça aide pour ça. »
- Des différences subtiles de la langue anglaise : _keystone_ vs. _kidney
  stone_
- Questions de rythme : Christophe était à l'aise sur la partie HTML. La
  première partie (conversion en numération romaine) a demandé beaucoup plus
  d'attention. « C'est un bon exercice que de chercher le plus petit chemin
  (qui apporte un plus) ».
- Simon : « j'ai beaucoup dit que je n'aimais pas les outils qu'on a utilisé.
  C'est étonnant. » Concernant JavaScript, « le format et la vitesse étaient
  adaptés à mon niveau (plutôt débutant). J'ai appris des trucs… malgré moi. »
  Concernant HTML, « j'ai l'impression qu'il me manque beaucoup de choses
  préalables pour suivre l'exercice. J'anticipe que je vais louper des trucs. »
- Utiliser tmux, c'est pas mal - chacun a l'impression d'être chez lui (dans
  son ordi).
- Beaucoup de manipulations Vim
- Inquiétude de ne pas faire beaucoup d'exercice d'ici la prochaine fois… et de
  tout oublier ?
- JavaScript ? Python ?
- Côté « différent » d'avoir des personnes nouvelles avec qui coder :
  - Simon : « c'était bien d'avoir une personne d'un niveau meilleur que moi,
    mais qui révise en même temps que moi : ça donne un regard différent sur
    les choses que j'apprends. » Intérêt d'apprendre des choses en même temps
    que d'autres les apprennent, de devoir formuler des choses qui paraissent
    évidentes.
  - Christophe : « c'était bien. C'était la première fois que ce n'était pas un
    cours particulier. Être dans le rôle de celui qui montre – même si je ne
    suis pas sûr de là où je vais. C'est par nécessité que j'ai cherché des
    petits pas. »

## Pour la prochaine fois

- Continuer (ou finir ?) l'exercice de conversion en numération romaine
- Poursuivre l'exercice d'écriture d'une page de tableau de bord HTML / CSS
