# myTERM - Importer et Exporter et gérer les ressources

Un outil d'administration (utilisable sur le serveur) permet de gérer directement la base de données.

**Comment démarrer la console d'importation/exportation?**
* Ouvrir le dossier de commandes de myTerm
* Exécuter la commande ImportExport.sh
* Utiliser la console d'importation

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp0.png)

La console comporte un ensemble d'onglet pour chaque opération

### Importer des formats XML (TBX)

Cette page permet l'importation des fichiers au format XML. Les formats supportés sont:
* TBX-BASIC 
* XDXF [https://en.wikipedia.org/wiki/XDXF]

Les paramètres à fournir sont:
* nom du fichier à charger
* nom de la ressource dans myTERM après chargement.

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp1.png)

### Importer d'autres formats 

Il existe beaucoup de terminologies qui ne sont pas au format xml. Nous avons identifié deux grandes familles celles qui sont sous forme de texte avec des préfixes. Et celles qui sont formatées avec des colonnes. Il est possible de décrire dans un fichier, le modèle permettant de faire l'association des champs avec les noms des champs de myTERM. (Une description complète des modèles doit être faite!)

Les paramètres à fournir sont:
* nom du fichier à charger
* nom du modèle
* le type du modèle
* nom de la ressource dans myTERM après chargement.

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp2.png)

**Exemple de modèle PREFIX**

Le fichier suivant est un exemple de fichier préfixé. En l'examinant attentivement, il est possible 

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp7.png)

En l'examinant attentivement, il est possible de définir le modèle suivant.

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp8.png)

**Exemple de modèle POSFIX**
¨
Ceci est un exemple de terminologie dans un fichier utilisant des colonnes.

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp9.png)

On associera pour chaque colonne un champ de myTERM

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp10.png)

Le modèle positionnel suivant montre comment un fichier au format UTX [http://www.aamt.info/english/utx/] peut être chargé 

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp11.png)

### Exporter au format TBX

Cette page permet d'exporter une ressource au format TBX.

Les paramètres à fournir sont:
* nom du fichier exporté
* nom de la ressource dans myTERM à exporter.

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp3.png)

exemple du contenu du fichier exporté

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp12.png)

### Supprimer une ressource

Cette page permet de supprimer une ressource. Pour que la suppression soit possible, il faut supprimer tous les utilisateurs associés à cette ressource (mode admin)

Les paramètres à fournir sont:
* nom de la ressource dans myTERM à supprimer.

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp4.png)

### Fusionner une ressource
Il est possible de fusionner une ressource dans une autre. Les concepts et les termes de la ressource fusionnée sont transféré dans la ressource cible.

Les paramètres à fournir sont:
* nom de la ressource à fusionner dans myTERM.
* nom de la ressource cible dans myTERM.

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp5.png)

### Exporter dans un format lisible

Il est possible d'exporter toute une ressource sous un format lisible dans un seul fichier.

Les paramètres à fournir sont:
* nom du fichier.
* nom de la ressource à exporter dans myTERM.
* langue des libellés (EN, FR, ...).

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp6.png)

Aperçu d'un export lisible.

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp13.png)

l'apparence des champs de l'export est piloté par un fichier css qui peut-être modifié par l'utilisateur.

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp14.png)

### erreurs lors de l'importation d'un TBX

**message:**

_Upload:_

   _File Name: C:\MYTERM\private\FTI_Petrovic_2014.tbx_

   _Resource Name: STUDENT_TBX type: TBX-BASIC_

_try to remove Resource if exist : STUDENT_TBX_

_NO RETURNED VALUES for :STUDENT_TBX_

_This ressource doesnt exist :STUDENT_TBX_

_start loading file : C:\MYTERM\private\FTI_Petrovic_2014.tbx, format:TBX-BASIC_

_**java.io.FileNotFoundException: C:\Users\KMS\Documents\Altova\RR_MapForce_FTI_Asbest\TBXcoreStructV02.dtd (Le chemin d'accès spécifié est introuvable)**_

**Que faire?**

Il faut modifier le chemin du fichier _TBXcoreStructV02.dtd_ pour pointer vers une version existant dans votre système (dans MYTERM/test/... par exemple)
