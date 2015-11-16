# Vue globale de la plate-forme

Sur cette plate-forme TAO, nous avons réuni un ensemble de logiciels libres (myCAT, myTERM, myPREP distribués par la fondation Olanto). L'idée étant de pouvoir supporter une gestion complète du cycle de traduction. Cette plate-forme est destinée aux enseignants, aux étudiants. Mais elle peut aussi être utilisé par des traducteurs professionnels.

* Collecter des bitextes pour créer un corpus du domaine et les visualiser avec un concordancier
* Faire le référencement des textes à traduire (trouver les documents du domaine)
* Gérer des terminologies de domaines et les exporter au format TBX
* Créer des mémoires de traduction à partir des bitextes (TMX)
* traduire dans un environnement permettant d'inclure les ressources des TMX et TBX.

L'idée étant aussi que chaque traduction vient enrichir le corpus existant et donc facilitera la prochaine traduction.

Nous avons réuni sur dans cet environnement des outils qui sont utilisés quotidiennement dans de grandes organisations.

### myCAT - Concordancier et Référencement

myCAT est un concordancier, c'est-à-dire un moteur de recherche qui, en plus d'afficher des documents pertinents, montre également leur traduction (s'ils ont déjà été traduits) et aligne automatiquement les versions en langue source et en langue cible sur les occurrences des termes recherchés. myCAT comporte deux modules :
* L'aligneur de textes affiche et aligne automatiquement les versions source et cible d'un document donné.
* Le détecteur de citations compare un document à traduire avec l'ensemble des documents déjà traduits auparavant pour détecter d'éventuels passages repris. Il affiche et aligne ensuite les versions source et cible de ce document de référence.

Exemple de recherche dans le corpus
![global1](https://github.com/olanto/EDUCATION/blob/master/image/global1.png)

Exemple de résultat de référencement
![global2](https://github.com/olanto/EDUCATION/blob/master/image/global2.png)

Exemple de statistiques de référencement
![global3](https://github.com/olanto/EDUCATION/blob/master/image/global3.png)

### myPREP - produire des mémoires de traduction TMX

myPREP est un aligneur de textes, c’est-à-dire un outil qui permet d’aligner automatique deux à deux les documents dans un corpus multilingue. Le résultat de l’alignement est une mémoire de traduction au format TMX. L’alignement se fait au niveau phrase. myPREP permet aussi : 
* la production de corpus d’entraînement pour la traduction statistique (format Moses). Ces corpus sont divisés en plusieurs parties permettant l’entraînement, le réglage et l’évaluation.
* L’alignement de corpus comparables. Le résultat de l’alignement est un ensemble de pair de phrases associées à un score, le nombre de termes alignés, la longueur des phrases permettant un filtrage.
* La production de bitextes (similaire à Terminotix)

Exemple de fichier TMX produit par l'alignement
![global5](https://github.com/olanto/EDUCATION/blob/master/image/global5.png)

Exemple de fichier Bitext produit par l'alignement
![global6](https://github.com/olanto/EDUCATION/blob/master/image/global6.png)

### myTERM - gérer des terminologies TBX

myTERM est un gestionnaire de Terminologie basé sur TBX, permettant d’importer des terminologies selon plusieurs formats. Il permet aussi l'édition de termes.

Interface de recherche du gestionnaire de terminologie
![global4](https://github.com/olanto/EDUCATION/blob/master/image/global4.png)

### OmegaT - Traduire dans un environnement adapté

OmegaT est un éditeur destiné au traducteur. Il est aussi proposé en licence de logiciel libre ([site officiel OmegaT](http://www.omegat.org/fr/omegat.html)) est un logiciel qui propose toutes les fonctions standard d'un outil de TAO : création, importation et exportation de mémoires de traduction, correspondances partielles à partir des mémoires de traduction, recherche dans les glossaires, de même que dans les documents de référence et dans les concordances.

Environnement d'édition de la traduction incluant les TMX et les glossaires
![global7](https://github.com/olanto/EDUCATION/blob/master/image/global7.png)

### Autres modules

La fondation Olanto propose d'autres modules qui ne font pas partie de cette plate-forme

myMT est un outil de traduction automatique basé sur le logiciel libre de traduction statistique Moses.  myMT est composé de deux parties : les serveurs de traduction (back-end) et le serveur de gestion (front-end).  Sur les serveurs de traduction sont stockés les modèles de traduction et assurent la traduction. Le serveur de gestion assure le découpage en phrase des textes à traduire et gère les traductions en fonction des langues. Cette architecture permet de construire des infrastructures complexes possédant de nombreux serveurs de traduction permettant de traduire simultanément plusieurs phrases à la fois et de gérer plusieurs couples de langues.

How2Say permet d’explorer un corpus multilingue pour en extraire les traductions terminologiques selon une méthode statistique.



