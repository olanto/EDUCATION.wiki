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

Ou bien, des entrées existent et elles sont affichées dans la liste. En sélectionnant une entrée, on peut commencer à la modifier.

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm14.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm15.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm16.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm17.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm18.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm19.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm20.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm21.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm22.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm23.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm24.png)

![myterm](https://github.com/olanto/EDUCATION/blob/master/image/myTerm25.png)


