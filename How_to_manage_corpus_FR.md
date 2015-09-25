# Gérer le corpus de documents

**Où mettre les documents**

Dans le dossier _myCAT_ sur le bureau se trouve un lien _myCAT docs_ pointant vers le dossier ou se trouve le corpus.

On peut aussi retrouver ce dossier depuis _home/MYCAT/corpus_. Dans ce dossier, on trouve 4 dossiers.
* _docs _: c'est ici que l'on doit ajouter des documents pour le concordancier
* _source_: gérer automatique par myCAT, on trouve ici les conversions
* _bad_: gérer automatique par myCAT, on trouve ici les documents ayant un problème de conversion
* _txt_: gérer automatique par myCAT, on trouve ici les txt segmentés des documents

**Comprendre l'organisation**

Si vous n'avez pas modifié ce dossier, vous devez avoir trois dossiers:
* _Glossaries_: c'est ici que l'on doit ajouter des glossaires (document avec plusieurs langues) pour le concordancier
* _Olanto demo_: c'est ici que se trouve les documents de la démo
* _myFolder_: c'est ici que vous pouvez ajouter des documents

L'organisation des dossiers et sous-dossiers agit directement sur la structure des collections du concordancier. Dans le dossier des démos, on a un dossier small-collection contenant des sous dossiers UNO, WIPO et WTO. Cette structure est directement reproduite dans les collections de myCAT.

La structuration des dossiers permettra donc d'organiser les domaines des documents.

**Gérer les langues**

La concordance entre documents traduits pour des langues différentes se fait en ajoutant un suffixe \_XX au nom du document. Par exemple, si j'ai le document _ManuelUtilisateur.doc_ en français, arabe, russe et anglais. Les documents: _ManuelUtilisateur\_AR.doc, ManuelUtilisateur\_FR.doc, ManuelUtilisateur\_RU.doc et ManuelUtilisateur_EN.doc_ seront tous mis dans le même dossier.

Les glossaires (documents avec plusieurs langues) sont mis dans le dossier _Glossaries_ qui peut lui aussi avoir sa propre organisation. Les glossaires possèdent plusieurs suffixes, par exemple si vous avez un glossaire de termes français, arabe, russe  _DictMécanique.doc_. Ce document doit être renommé _DictMécanique\_FR\_AR\_RU.doc_.

**Indexer les nouveaux documents**

Dans le dossier _myCAT_ sur le bureau se trouve un lien _myCAT commands_ pointant vers le dossier ou se trouve le les commandes de myCAT. Les commandes écrites en majuscule sont les commandes principales. Nous avons:
* _RESTART_ : relance le service myCAT sans indexer les documents.
* _UPDATE and RESTART_ : ajoute à l'index courant, les documents et relance le service myCAT sans indexer les documents.
* _CLEAR, UPDATE and RESTART_ : recrée complètement la structure de l'index et ajoute à l'index courant, les documents et relance le service myCAT sans indexer les documents.

Il faut donc utiliser la deuxième ou troisième commandes pour ajouter les documents.








