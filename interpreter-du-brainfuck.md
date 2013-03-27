Le but de l'exercice consiste à prendre en entrée un programme écrit en
langage [Brainfuck](http://fr.wikipedia.org/wiki/Brainfuck) et d'afficher
en sortie le résultat de l'exécution du programme.

Par ordre de difficulté croissante, on s'intéressa à implémenter :  
L'instruction `.` (affichage)  
Les instructions `+` et `-` (incrémentation et décrémentation)  
Les instructions `>` et `<` (déplacement du pointeur courant à droite et
à gauche)  
Les instructions `[` et `]` (branchements conditionnels)
L'instruction `,` (lecture de la saisie d'un utilisateur)

# Un possible test de recette
`++++++++++[>+++++++>++++++++++>+++>+<<<<-]>++.>+.+++++++..+++.>++.<<+++++++++++++++.>.+++.------.--------.>+.>.` doit afficher à l'écran _Hello World!_

# Variantes pour compliquer les choses
Certains langages se prêtent mieux que d'autres à la manipulation de listes (ici, une liste d'instructions) et à la modélisation d'une bande infinie. On peut essayer de
faire cet exercice dans un langage moins coopératif.

On peut également refaire l'exercice dans un nouveau langage qu'on souhaite apprendre.

----

Cette page fait partie du [[Kata Logue]].
