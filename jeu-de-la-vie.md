Dans ce kata, il s'agit d'implémenter une version graphique du
[Jeu de la vie de Conway] (http://fr.wikipedia.org/wiki/Jeu_de_la_vie).

La vue du jeu est une grille de cases, chaque case pouvant être allumée ou éteinte.
L'état N de la grille est entièrement calculable à partir de l'état de la grille (N - 1) :
* Lorsqu'une case allumée a pour voisines deux ou trois cases allumées, elle reste allumée.
* Lorsqu'une case éteinte a pour voisines trois cases allumées, elle s'allume.
* Dans tous les autres cas, elle s'éteint ou reste éteinte.

----

Cette page fait partie du [[Kata Logue]].
