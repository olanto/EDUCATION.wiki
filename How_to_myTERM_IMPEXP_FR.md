# myTERM - Importer et Exporter et gérer les ressources

Pour pouvoir administrer myTerm, il faut posséder le rôle ADMIN. Par défaut, l'utilisateur admin (mot de passe: admin) possède ce droit. Il est conseillé de changer le mot de passe si myTerm est publié sur le Web.

### Importer des formats XML (TBX)

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp1.png)

### Importer des formats autres

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp2.png)

### Exporter au format TBX

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp3.png)

### Supprimer une ressource

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp4.png)

### Fusionner une ressource

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp5.png)

### Exporter dans un format lisible

![mytermimpexp](https://github.com/olanto/EDUCATION/blob/master/image/mytermImpExp6.png)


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
