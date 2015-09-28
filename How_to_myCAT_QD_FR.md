# myCAT - Référenceur (Quote Detector)

myCAT est contient aussi un référenceur. Cette outil permet de trouver pour un document à traduire, toutes les expressions (qui ont une certaine longueur) qui ont déjà été traduites. Le résultat est directement accessible dans le texte à traduire. Les expressions déjà traduites s'affichent en jaune et sont associées aux documents les contenant. Les résultats sont affichés comme dans le concordancier. Cette outil permet donc d'économiser du temps lors de la traduction avec les longs passages qui sont déjà traduits et aussi de donner aux traducteurs un corpus de référence pour les expressions plus courtes. Le référencement est accessible depuis le concordancier.

### Comment démarrer myCAT?
* Ouvrir le dossier de commandes de myCAT
* Exécuter la commande RESTART.sh
* mettre le mot de passe dans la console (x) 
* ouvrir le lien du navigateur de myCAT

### Accès au référenceur

A l'ouverture, on trouve la page du concordancier. le bouton QD amène au référenceur.
 
![mycat1](https://github.com/olanto/EDUCATION/blob/master/image/mycatQD1.png)

On doit alors voir une image semblable à ceci.

![mycat1](https://github.com/olanto/EDUCATION/blob/master/image/mycatQD2.png)

Si vous avez déjà utilisé le concordancier, vous voyez que l'interface présente des similarités. Les choix des langues, la gestion des collections et les boutons d'aide et de redimensionnement fonctionnent aussi de manière similaire et ne seront pas décrits à nouveau.

le bouton TA permet de retourner au concordancier.


### Lancer un référencement

**télécharger le texte à référencer**

Le document à référencer doit être téléchargé (formats supportés odt, doc, docx, pdf, html et txt-utf8). Le bouton _Browse _permet d'ouvrir la fenêtre de dialogue pour rechercher le document à télécharger. La séléction déclenche la conversion du document. (par défault la taille limite des téléchargements est de 3MB)

**réglage des paramètres**

Avant de lancer le référencement, il convient de spécifier les paramêtres suivants:
* langue source: la langue du document téléchargé
* langue cible: la langue dans laquelle le document doit être traduit
* Eventuellement la collection des documents à examiner (par défaut tous)
* La longueur minimun des expressions recherchées. La longueur minimun indique que les expressions doivent avoir n termes (au minimum). Les expressions trouvées peuvent être beaucoup plus longues. Les mots outils (stop words) ne sont pas comptés. Donc l'expression "ne sont pas de la" comptent pour 0 termes (si le fichier des mots outils est vide, ils sont tous comptés). On peut faire plusieurs référencement à 3 pour repérer des expressions courtes à 6 pour des expressions plus importantes.

![mycat1](https://github.com/olanto/EDUCATION/blob/master/image/mycatQD3.png)

On lance le référencement en cliquant sur le bouton _GO_. Le temps d'attente dépend de la longueur du document à référencer et du nombre de documents dans le corpus.

### Utiliser le résultat du référencement

La tâche est terminée quand l'écran est rafraichit et affiche le texte avec les expressions référencées en jaune, comme ci-dessous.

![mycat1](https://github.com/olanto/EDUCATION/blob/master/image/mycatQD4.png)

Les citations sont numérotées [_R1][E1], [R2][E2]_ , ... Le _R_ marque le début de la citation, le _E_ sa fin. Parfois les citations peuvent avoir des termes communs. Le système cherche la plus longue citation, donc nous n'avons pas d'imbrication de citation. En cliquant sur une citation, la liste des documents contenant la citation est affichée. On procédera commme dans le concordancier pour afficher les détails des documents.

Les boutons de navigation << et >> permettent de passer d'une citation à l'autre.

![mycat1](https://github.com/olanto/EDUCATION/blob/master/image/mycatQD5.png)

Comme dans le concordancier, nous avons les indications et les boutons de navigation dans le document affiché.

![mycat1](https://github.com/olanto/EDUCATION/blob/master/image/mycatQD6.png)

Le bouton _Save_ du bandeau principal permet de sauver le document de référencement. Ceci permet de conserver des référencements sans devoir les recalculer. Pour afficher à nouveau le résultat du référencement, il suffit de recharger le document avec le bouton _Browse_.

![mycat1](https://github.com/olanto/EDUCATION/blob/master/image/mycatQD7.png)

### Comprendre les statistiques

L'ensemble des citations sont compilées dans un rapport statistique que l'on trouve en fin de document. La statistique se compose de trois partie:

**Informations générales** qui contiennent:
* Statistics of document C:\MYCAT\test\test.doc
* Total number of words: 155
* Number of references found: 6
* Number of words found in references: 123 (79,4%)
* Minimum of consecutive words: 4
* Collection: All collections
* Date: Fri Nov 23 12:14:33 CET 2015

**Informations sur les documents de référence**

Par ordre d'importance (les documents contenant le plus de référence), on a un tableau contenant:
* le nom du document de référence
* le % de couverture par rapport au document à traduire.
* les numéros des citations


![mycat1](https://github.com/olanto/EDUCATION/blob/master/image/mycatQD8.png)


**Informations sur les citations**

Par ordre d'importance (les citations les plus longues), on a un tableau contenant:
* le numéro de la citation
* le texte de la citation
* la liste des noms des documents contenant la citation

![mycat1](https://github.com/olanto/EDUCATION/blob/master/image/mycatQD9.png)



