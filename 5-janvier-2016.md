## Participants

[[Yannick Francois]]  
[[Emmanuel Gaillot]]  
[[Christophe Robillard]]

[]()

## Les dernières nouvelles

- Exo triangle Sierpinski en JavaScript dans le navigateur (L-System)
  - … mais pas en TDD
  - deux problèmes :
    - comment importer un module JavaScript qui expose les fonctions publiques
      avec `module.exports` ?
    - comment dimensionner le canevas pour contenir un dessin « plus grand » ?

De nouvelles envie d'apprentissage :
- Comment bosser avec un graphiste ? Comment (bien) séparer les rôles graphiste
  / développeur ? Comment HTML-iser un site conçu sous Photoshop ?
- S'améliorer en HTML / CSS
- Projets DIY-IoT avec un kit Makey-Makey et développer une API de banque de
  sons

Des rumeurs : des nouveaux en février !

## Ce qu'on prévoit de faire

- Christophe montre ce qu'il a fait
- Des tests pour du code dans le navigateur
- Du CSS et du HTML (mais beau)


## Ce qu'on a fait

### Christophe montre le code pour l'exercice qu'il a fait
- Ça marche ! :)
- Attention à la différence entre `<canvas width="600">` et `<canvas
  style="width: 600px">`
- révision sur `module.exports` et l'ajout de méthodes à un objet
- révision sur la construction `(function (p) { … })(unParam)`

### On révise HTML et CSS
- Un bandeau avec un titre en haut de page
  - appliquer un style sur une classe plutôt que sur une balise
- Un texte à gauche, un autre à droite (deux colonnes de 50%)
  - `<span>` vs. `<div>`
  - `display: inline-block`
  - Supprimer la duplication entre deux sélecteurs CSS

## Ce qu'on a (ré)appris aujourd'hui … Pas mal de choses :)

Côté JavaScript :
- On est plus rassurés quand on se sent moins seuls
- Une fonction anonyme qui n'est pas exécutée ne sert à rien
- On a vu comment exposer une fonction qui sera utilisée soit par `node`, soit
  par un navigateur
- Utilisation de l'idiome `typeof bidule === "undefined"`

Côté HTML / CSS :
- C'est utile de passer son code HTML au W3C Validator
  - nécessité de renseigner le _doctype_
  - nécessité de renseigner l'encodage de caractères
  - nécessité de mettre une balise `<title>`
  - on n'est pas obligés de mettre des balises `<html>`, `<head>`, `<body>`
- On a vu comment relier une CSS à la page HTML avec la balise `<link>`
- Ne pas styler les balises dans la CSS (éviter les dépendances entre le DOM et
  les styles)
- Utilisation du style `background-color` pour débugguer

Sur le format :
- On n'a pas fait ce qu'on avait prévu… mais c'était peut-être plus raisonnable
  ?
- On a commencé avec plus d'énergie que les fois précédentes
- L'impression d'avoir beaucoup appris aujourd'hui (ressenti un « effet déclic
  »)
- Christophe a demandé la pause, et ça a bien marché

## Pour la prochaine fois
- Écrire le HTML / CSS d'une page de tableau de bord
  - … avec un design « responsive » (mais sans _media query_)
- Devoir de recherche : comment tester un programme qui affiche quelque chose
  dans un canevas ?
