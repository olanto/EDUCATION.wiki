# myCAT - Concordancier (Text ALigner)

myCAT est un concordancier, c'est-à-dire un moteur de recherche qui, en plus d'afficher des documents pertinents, montre également leur traduction (s'ils ont déjà été traduits) et aligne automatiquement les versions en langue source et en langue cible sur les occurrences des termes recherchés. myCAT comporte deux modules :
•L'aligneur de textes affiche et aligne automatiquement les versions source et cible d'un document donné.

### Comment démarrer myCAT?

•Ouvrir le dossier de commandes de myCAT
•Exécuter la commande RESTART.sh
•mettre le mot de passe dans la console (x)
•ouvrir le lien du navigateur de myCAT

### Accès au concordancier

Le concordancier est un outil "Web Based". Il est donc accessible comme une page d'un site (En réglant, les paramètres réseau de la machine virtuelle, il est possible de publier l'application sur le réseau et d'accéder à myCAT depuis d'autres postes de travail). L'application est supportée par différent Browser Internet Explorer, Firefox, Chrome, Safari, ...

Au démarrage, on doit voir un écran semblable à celui-ci. Il est possible de redimensionner la fenêtre et de replacer les éléments en appuyant sur le bouton _resize_ Et de choisir une langue pour l'interface (_User Lang_). Pour éviter de créer des images pour chaque langue, nous commentons uniquement l'interface en anglais.

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat1.png)

### première approche

Le concordancier est extrêmement simple à utiliser: l'utilisateur définit les langues source et cible (éventuellement une collection spécifique) ainsi que l'expression recherchée. la recherche est lancée avec le bouton _GO_.

**Choisir les langues**

Premièrement sélectionnez la langue source et cible proposé dans la liste. Les langues sont spécifiés par la codification ISO-639-1 code:   EN: English   ES: Spanish   FR: French, etc.

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat2.png)

**Spécifier les collections pour la recherche**

A l'ouverture, aucune collection n'est sélectionnée (_No Col._). La recherche se fait sur l'ensemble des documents. En cliquant sur le bouton _No Col._, il est possible de spécifier une ou plusieurs collections pour restreindre la recherche. Par exemple WIPO/PLT.

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat3.png)

En cliquant sur le bouton _Set Selection_, la fenêtre se ferme et le bouton change de nom et indique que des collections sont sélectionnnées (_Col. Set_).

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat4.png)

On peut sélectionner plusieurs collections. Il faut savoir que l'ordre des "clics" va influencer l'ordre d'affichage des résultats. Les documents appartenant à une collection sélectionner avant une autre seront placés en tête de liste. Ceci permet de donner une préférence à certaines collections.

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat5.png)

Pour supprimer le filtre des collections, il suffit d'ouvrir la boîte des collections et de cliquer sur le bouton _Clear selection_. Pour la suite, on suppose que le filtre n'est pas actif.

### Les termes recherchés et les expressions de recherche

En entrant _human rights_ dans le champ de la recherche et en cliquant sur le bouton _GO_. On déclenche la recherche pour les langues spécifiées (ici EN->FR). Les documents résultats sont affichés dans la _Hit List_. En cliquant sur un document particulier, il s'affiche dans les deux langues et se positionne sur la première expression rencontrée dans le document source. Le document cible s'aligne sur le même passage (qui peut être mis dans le presse-papier pour être utilisé dans l'édition de traduction)


![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat6.png)

Le nombre de documents affichés dans la liste de résultat est limité à 200 (par défaut). Le nom et son chemin peuvent être visualisé en positionnant la souris sur le document. 

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat7.png)

En cliquant sur le nom du document, on affiche les deux documents côte à côte. le focus est mis sur la première occurrence trouvée de l'expression recherchée. En bas dans la fenêtre de message est affiché le nombre d'occurrences (xx/55 dans notre cas). Les boutons _<<_ et _>>_ permettent de passer d'une occurrence à l'autre.

Dans la figure si dessous, bien que l'utilisateur avait recherché _human rights_, il a sélectionné une autre expression dans le texte source _Fundamental Freedoms_. Il est possible de réaligner les deux documents sur ce passage en utilisant le bouton _Align_.

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat8.png)

Il est aussi possible de faire des recherches à l'intérieur d'un document particulier en utilisant le bouton _Search_ qui affiche un fenêtre pour saisir le texte de la recherche. A nouveau les documents sont alignés si la recherche trouve l'expression. 

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat9.png)

Dans notre cas, nous avions recherché _human rights instruments_


Le bouton _Original_ permet de retrouver l'original du document (.odt, doc, pdf) et de l'afficher dans le navigateur si ce dernier supporte l'affichage du type du document.

Les boutons <<, >>, Search, Align, Original sont activables dans le contexte du document source et dans celui du document cible.

Seul le bouton Save est du coté du document source. Il permet de téléchargé un .zip avec toutes les versions (toutes langues) d'un documents. le nom du .zip est celui du document.

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat10.png)

Le contenu du document contient toutes langues disponibles pour ce document.

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat11.png)

### Recherches avancées

Les recherches simple permettent de recherché des expressions simples (qui peuvent comprendre des chiffres) les apostrophes et les mots outils (stopword) sont éliminés de la recherche.

**Utiliser le caractère joker (wildcard *)**

Il est possible de rechercher un terme contenant le * qui agit comme un caractère joker.Le caractère joker peut être ajouter n'importe où dans le mot:
* la recherche de _global_* peut retrouver: _global_, _globalized_, _globalization_, etc.
* la recherche de _*conditioning_ peut retrouver: _conditioning_, _preconditioning_, _reconditioning_, etc.
* la recherche de _labo*r_ peut retrouver: _labor _et _labour_.

Il est possible d'ajouter plusieurs joker dans le mot:
* la recherche de _*condition_* peut retrouver: _condition, conditioned, preconditioning,_ etc.
* la recherche de _\*con\*ition*_ peut retrouver: _condition, contrition, conditioned, preconditioning_, etc.

L'utilisation du joker est limitée à un seul mot. On peut examiner l'expansion de la requête en plaçant la souris sur le bouton _GO_.

L'utilisation du joker peut être associée à un autre terme. Par exemple, l'expression _Ministry of Labo*r_ peut trouver _Ministry of Labour_ ou _Ministry of Labor_.

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat12.png)

**Rechercher un fichier par son nom**

Si l'on clique sur le bouton GO alors que le champ est vide, le système montre les premiers fichiers du corpus. Dès qu'une expression de recherche commence par /, elle est interprétée comme une recherche sur les noms de fichiers. On utilise aussi le caractère joker (*) pour effectuer les recherches. Dans notre exemple avec _/\*RES\*_, on recherche tous les fichiers qui contiennent _RES_.

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat13.png)

**Rechercher une expression exact**

Si l'expression recherchée doit être exactement celle que l'on trouve dans le document, alors il faut mettre des " (quote) autour de l'expression. Ceci permet d'éviter que les mots outils disparaissent de la requête. La requête _information for users_ recherche _information_ suivi de _users_, car le terme _for_ est un mots outils. Les expression _information from users_ ou _information to users_ font donc potentiellement parties des résultats car _from _et _to _sont aussi des mots outils. En plaçant  _"information for users"_ entre guillemets, on s'assure que le mot for sera dans les expressions trouvées.

**Opérateurs de recherche**

Les exemples que nous avons vus étaient du type Term1 Term2 ... TermN où implicitement les termes se succédaient. On peut séparer les termes par les opérateurs suivants
* _term1 AND term2_ : les documents trouvés possèdent le term1 et le term2. 
* _term1 OR term2_ : les documents trouvés possèdent le term1 ou le term2
* _term1 NEAR term2_ : les documents trouvés possèdent le term1 et le term2 et ils sont proches, quelques mots les séparent.
* _"exact expression" CLOSE "exact expression"_ : les documents trouvés possèdent les deux expressions exacts et elles sont proches, quelques mots les séparent.


![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat14.png)

![starting VM in VirtualBOx](https://github.com/olanto/EDUCATION/blob/master/image/mycat15.png)


### Comment ajouter des documents dans le concordancier?
[voir gérer le corpus](How_to_manage_corpus_FR)







