# myTERM - Gestionnaire de terminologie

myTERM est un gestionnaire de Terminologie basé sur TBX, permettant d’importer des terminologies selon plusieurs formats. Il permet aussi l'édition de termes. L'importation peut être faite depuis des fichiers TBX,UTX,... l'exportation est effectuée au format TBX.

### Comment utiliser myTERM ?
* Exécuter la commande RESTART tomcat.sh
* ouvrir le lien du navigateur de myTerm
* user:demo password:demo (mode lecture)
* user:admin password:admin (donne tous les droits)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm1.png)

### Accès au Gestionnaire de terminologie

Le gestionnaire de terminologie est un outil "Web Based". Il est donc accessible comme une page d'un site (En réglant, les paramètres réseau de la machine virtuelle, il est possible de publier l'application sur le réseau et d'accéder à myTERM depuis d'autres postes de travail). L'application est supportée par différent Browser Internet Explorer, Firefox, Chrome, Safari, ...

Au démarrage (après avoir entré le mot de passe), on doit voir un écran semblable à celui-ci. Il est possible de redimensionner la fenêtre, en rechargeant la page les éléments se replacent.

l'accès à http://--host-address---/myTerm/ donne accès à la langue par défaut (anglais)
* http://--host-address---/myTerm?lang=fr donne accès à l'interface en français
* http://--host-address---/myTerm?lang=en donne accès à l'interface en anglais

il est possible d'ajouter des nouvelles langues pour l'interface.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm2.png)

### Rechercher un terme

La recherche d'un terme nécessite de fixer la langue source et la langue cible.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm3.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm5.png)

La recherche peut être effectuée sur l'ensemble des ressources (glossaires) ou sur une ressource en particulier

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm4.png)

Si les termes sont marqués par un domaine, alors il est aussi possible de restreindre la recherche.


![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm6.png)

Dans le champ de recherche, on peut mettre l'expression à rechercher. Ici le % sert de caractère joker. En mettant seulement %, le système rapporte les 1000 premières fiches terminologiques.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm7.png)

Le résultat affiche dans la colonne de gauche la liste des termes qui correspondent aux critères de recherche ainsi que les termes (liés par la langue cible. En cliquant sur un terme, on affiche les détails.

Rappelons qu'une fiche terminologique est associée à un concept qui peut avoir plusieurs termes pour la langue cible et pour la langue source.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm8.png)

### Mettre à jour une fiche terminologique

La rédaction de nouvelle fiche (ou la modification) nécessite que l'utilisateur possède le rôle REDACTOR. Dans ce cas un nouvel onglet apparaît (WorkSpace Espace de travail) et permet la modification.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm9.png)

Il faut à nouveau sélectionner la langue source

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm10.png)

Il faut à nouveau sélectionner la ressource sur laquelle on veut travailler.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm11.png)

La colonne de droite est divisée en deux. La partie inférieure montre les fiches en cours d'élaboration. Les termes édités n'apparaissent plus (ou pas) lors des recherches. Ils sont temporairement la propriété de l'utilisateur.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm12.png)

L'ajout ou la modification d'une fiche se fait de la même manière. On entre le terme dans le champ de recherche et on clique sur le bouton _Add_. Deux cas sont possibles. Aucune entrée existe pour ce terme (comme ci-dessous) et on peut alors créer une nouvelle entrée (bouton Create).

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm13.png)

Deux cas sont possibles. Aucune entrée existe pour ce terme (comme ci-dessous) et on peut alors créer une nouvelle entrée (bouton Create).

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm14.png)

Ou bien, des entrées existent et elles sont affichées dans la liste. En sélectionnant une entrée, on peut commencer à la modifier. Il existe aussi une troisième possibilité. L'entrée existe, mais on veut créer un homonyme pour celle-ci. On utilise alors le bouton bouton _create a new entry_ (homonyme)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm15.png)

Sur une entrée, on peut modifier, ajouter ou supprimer des termes.

La partie haute de la fiche concerne le concept de la fiche. On peut définir le domaine (la définition et la source de la définition du concept). On y trouve aussi les actions:
* Save: Sauver toutes les modifications de la fiche.
* Submit: Soumettre au réviseur la fiche. La fiche disparaît de l'espace de travail et devient visible pour les réviseurs.
* Delete: Supprimer complètement la fiche.

Une nouvelle fiche apparaît uniquement avec le terme (à compléter) de la langue source. En utilisant le bouton pour _Add Term_, on peut ajouter les termes pour les autres langues.

Pour éditer un terme déjà existant, il faut utiliser le bouton Edit pour mettre le terme en mode édition.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm16.png)

Le bouton Delete au niveau d'un terme demande une confirmation. Seul le terme concerné est supprimé.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm17.png)

Le bouton Delete au niveau du concept demande une confirmation. Tous les termes concernés sont supprimés.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm18.png)

### Réviser une fiche

Nous avons vu que le rédacteur doit soumettre ses modifications au réviseur. Un nouvelle onglet apparaît pour les utilisateur ayant le rôle _REVISOR_.

La colonne de droite montre l'ensemble des fiches qui sont à réviser. Il est possible de choisir langue source, la ressource, le domaine pour restreindre cette liste et éventuellement spécifier un critère de recherche (par défaut le champ vide signifie tous les termes)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm19.png)

En cliquant sur une fiche, le réviseur choisit la fiche à réviser.

Il peut apporter des modifications dans les champs autant au niveau du concept qu'au niveau des termes

Le bandeau supérieur (au niveau du concept) permet d'agir globalement sur la fiche. Les actions sont les suivantes:
* _APPROVE\_ALL_ (Tout approuver) : Toute la fiche est approuvée avec tous ces termes, la fiche devient visible pour les utilisateurs.
* _SAVE_ (Sauvegarder) : Les modifications du réviseurs sont sauvegardées.
* _DISAPPROVE\_ALL_ (Tout rejeter) : La fiche est renvoyée au rédacteur pour être complétée.
* _ESCAPE_ (sortir) : La fiche est quittée sans modification

Le réviseur peut aussi effectuer la révision terme par terme. Les actions sont les suivantes:
* _APPROVE_ (approuver) : Le terme est approuvé. Le terme devient visible pour les utilisateurs.
* _DISAPPROVE_ (rejeter) : Le terme est renvoyé au rédacteur pour être complété.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm20.png)

Ces différentes actions sont accompagnées d'une fenêtre de validation permettant au réviseur de valider ou invalider la commande.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm21.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm22.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm23.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm24.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm25.png)


### Ajouter des liens ou des medias dans une fiche terminologique

Il est possible d'ajouter des informations (liens, images, sons, vidéos) dans la description de la fiche.

Dans l'exemple suivant, on voit comment constituer une terminologie pour la langue signée (langage des sourds) pour en insérant des vidéos.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/mytermMedia3.png)

Il existe 4 types de ressources:

* liens: \[\[links/tuning mysql.txt]]
* images: \[\[images/volcan.jpg]]
* sons: \[\[sounds/sound.mp3]]
* vidéos: \[\[videos/big_buck_bunny_720p_1mb.mp4]]

Ces liens sont insérés directement dans les champs décrivant le concept ou les termes. On voit ici que l'on peut insérer plusieurs liens pour une même fiche.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/mytermMedia1.png)

Le rendu du lien est exécuté quand la fiche est révisée. Les sons et les vidéos sont directement accessible avec le dispositif du navigateur.  

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/mytermMedia2.png)

## Syntaxe des liens

###'\[\[' media ('/'|'!') url ['|' parameters   ] ']]'**

### 4 types de media:

* links: \[\[links/tuning mysql.txt]]
* images: \[\[images/volcan.jpg]]
* sounds: \[\[sounds/sound.mp3]]
* vidéos: \[\[videos/big_buck_bunny_720p_1mb.mp4]]

###('/'|'!') url : interne ou externe

* / : indique que la ressource est interne (chemin dans le serveur de myTerm)
* ! : indique que la ressource est externe (chemin vers un serveur autre)

###['|' parameters ] paramètres optionnels

permet de modifier le paramètrage par défaut.

### exemples avec expression html

#### Liens:

* Lien interne sans paramètre: \[\[link/tuning mysql.txt]] --> \<A href="documents/tuning mysql.txt" target="_blank">tuning mysql.txt\</A>.

* Lien interne avec paramètre: \[\[link/tuning mysql.txt|optimise]] --> \<A href="documents/tuning mysql.txt" target="_blank">optimise\</A>.

* Lien externe sans paramètre: \[\[link!http://www.w3.org/]] --> \<A href="http://www.w3.org/" target="_blank">http://www.w3.org/ \</A>.

* Lien externe avec paramètre: \[\[link!http://www.w3.org/|W3C Web site]] --> \<A href="http://www.w3.org/" target="_blank">W3C Web site \</A>.

#### Images:

* Image interne sans paramètre: \[\[images/volcan.jpg]] --> \<IMG SRC="/images/volcan.jpg" width="200"/>

* Image interne avec paramètre: \[\[images/volcan.jpg|width="120"]] --> \<IMG SRC="/images/volcan.jpg" parameters/>

* Image externe sans paramètre: \[\[images!http://localhost:8080/images/volcan.jpg]] --> \<IMG SRC="http://localhost:8080/images/volcan.jpg" width="200"/>

* Image externe avec paramètre: \[\[images!http://localhost:8080/images/volcan.jpg|width="220"]] --> \<IMG SRC="http://localhost:8080/images/volcan.jpg" width="120"/>

#### Sons:

* Son interne sans paramètre: \[\[sounds/sound.mp3]] --> \<AUDIO src="/sounds/sound.mp3" autostart="false" controls="true">Your browser does not support the \<code>audio\</code> element.\</audio>

* Son interne avec paramètre: \[\[sounds/sound.mp3|autostart="true" controls="true"]] --> \<AUDIO src="/sounds/sound.mp3" autostart="true" controls="true">Your browser does not support the \<code>audio\</code> element.\</audio>

* Son externe sans paramètre: \[\[sounds!http://music.org/bach.mp3]] --> \<AUDIO src="http://music.org/bach.mp3" autostart="false" controls="true">Your browser does not support the \<code>audio\</code> element.\</audio>

* Son externe avec paramètre: \[\[sounds!http://music.org/bach.mp3|autostart="true"]] --> \<AUDIO src="http://music.org/bach.mp3" autostart="true">Your browser does not support the \<code>audio\</code> element.\</audio>

#### videos:

* Vidéo interne sans paramètre: \[\[videos/big_buck_bunny_720p_1mb.mp4]] --> \<VIDEO SRC="/videos/big_buck_bunny_720p_1mb.mp4"  width="400" height="300" autostart="false" controls="true" >\</VIDEO>

* Vidéo interne avec paramètre: \[\[videos/big_buck_bunny_720p_1mb.mp4|width="200" height="150" autostart="true" controls="true"]] --> \<VIDEO SRC="/videos/big_buck_bunny_720p_1mb.mp4"  width="200" height="150" autostart="true" controls="true" >\</VIDEO>

* Vidéo externe sans paramètre: \[\[videos!http://video.org/action.mp4]] --> \<VIDEO SRC="http://video.org/action.mp4"  width="400" height="300" autostart="false" controls="true" >\</VIDEO>

* Vidéo externe avec paramètre: \[\[videos!http://video.org/action.mp4|width="200" height="150" autostart="true" controls="true"]] --> \<VIDEO SRC="http://video.org/action.mp4"  width="200" height="150" autostart="true" controls="true" >\</VIDEO>











