Kata [[Recherche Dichotomique]] : ça a donné ça : [3fed1b](https://github.com/ut7/gymclub/commit/3fed1bafd1bdca43e001fbb795448bbdc0bdece8)

Quelques (re)découvertes :
* mocha -w ne sait pas détecter la création d'un nouveau fichier -- cela pose problème au premier require('recherche')
* git commit -p : utiliser 's' pour 'split', puis 'e' pour 'edit'
* pour voir les _trailing spaces_ dans vi : 
    * set listchars=trail:•
    * set list
* git push --force
* pour tracking des branches git, dans .gitconfig :

        [push]  
            default=tracking  