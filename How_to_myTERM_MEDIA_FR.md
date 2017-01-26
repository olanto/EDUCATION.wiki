# Ajouter des liens ou des medias dans une fiche terminologique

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

* Lien interne sans paramètre: \[\[links/tuning mysql.txt]] --> \<A href="documents/tuning mysql.txt" target="_blank">tuning mysql.txt\</A>.

* Lien interne avec paramètre: \[\[links/tuning mysql.txt|optimise]] --> \<A href="documents/tuning mysql.txt" target="_blank">optimise\</A>.

* Lien externe sans paramètre: \[\[links!http://www.w3.org/]] --> \<A href="http://www.w3.org/" target="_blank">http://www.w3.org/ \</A>.

* Lien externe avec paramètre: \[\[links!http://www.w3.org/|W3C Web site]] --> \<A href="http://www.w3.org/" target="_blank">W3C Web site \</A>.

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

### documents sur le serveur?

Dans le dossier d'installation _MYTERM_, il y a un sous-dossier _includehtmltag_. Celui-ci contient 4 dossiers:
* _links_
* _images_
* _sounds_
* _videos_
qui contiendront les documents à afficher.

le dossier _\_add_to_catalina_host_ contient les chemins virtuels. Les fichiers _xml_ doivent être ajoutés dans la configuration de la tomcat. Il est possible de déplacer ces chemins dans d'autres répertoires.

