# myTERM - Administration

Pour pouvoir administrer myTerm, il faut posséder le rôle ADMIN. Par défaut, l'utilisateur admin (mot de passe: admin) possède ce droit. Il est conseillé de changer le mot de passe si myTerm est publié sur le Web.

### Juste après l'installation

A l'initialisation, le système possède un seul utilisateur.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm1.png)

Une seule ressource de démonstration

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm2.png)

Quelques langues possibles.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm3.png)

La ressource de démonstration est modifiable par l'utilisateur admin.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm4.png)

L'utilisateur admin peut gérer les langues EN et FR.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm5.png)

Et quelques domaines pour effectuer des essais.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm6.png)

### La notion de rôle

myTerm possède 4 rôles de base:
* _READER_ : donne à la recherche dans la terminologie
* _REDACTOR_ : permet de modifier la terminologie
* _REVISOR_ : permet de valider la terminologie
* _ADMIN_ : permet d'administrer la terminologie

Ces rôles sont inclus les uns dans les autres. En possédant le rôle _REVISOR_ automatiquement, on possède les rôles _READER_ et _REDACTOR_. On doit donc uniquement attribuer le rôle plus élevé à un utilisateur.

### Ajouter un utilisateur

Commençons avec un exemple. Créons un nouvel utilisateur _demo_ qui peut uniquement consulter la terminologie.

On entre _demo_ dans le champ _email_, on lui attribue le rôle _READER_.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm7.png)

On lui attribue le statut _ACTIVE_. Et on clique sur _ADD_. On confirme la création. (pour raffraichir la liste on appuie sur _Display All_.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm8.png)

Un nouvel utilisateur s'affiche dans la liste. En cliquant sur les ???, on affiche tous les champs et on peut compléter (ou modifier) l'utilisateur. On lui donne aussi un mot de passe (Attention cette version affiche les mots de passe en clair pour l'administrateur, il convient de ne pas utiliser des mots de passe critiques actifs pour d'autres comptes!).

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm9.png)

En cliquant sur _SAVE_, on finalise notre opération. Par défaut, tout utilisateur actif ayant le rôle _READER _peut examiner les ressources _PUBLIC_. 

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm10.png)

### Ajouter une ressource

On entend par ressource, un ensemble de concepts et termes qui sont gérés de manière similaire. Il existe deux façons d'ajouter une ressource. Par l'interface admin ou en important la ressource.

Créons une ressource, _Tokipona Gloss_ (le tokipona est une langue créée). On définit la règle de confidentialité:
* _PUBLIC_: La ressource est par défaut visible de tous les utilisateurs
* _PRIVATE_: La ressource doit être explicitement accordée aux utilisateurs.

A Nouveau avec _ADD_ et _Display ALL_, on ajoute la ligne dans la liste des ressources.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm11.png)

En cliquant sur la ressource, on affiche tous les champs et on peut compléter (ou modifier) les informations.

Finir l'action avec _SAVE_.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm12.png)

### Ajouter une langue

Le Toki Pona est un nouveau language. On ajoute la langue.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm13.png)

On peut aussi éditer les informations.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm14.png)

### Ajoutons un utilisateur pour cette nouvelle ressource

On créé l'utililateur Sonja Lang (la créatrice du Toki Pona) avec le rôle REVISOR (mot de passe lang). 
![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm15.png)

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm16.png)

### Associer un utilisateur à une ressource et à ses langues.

Donner un rôle à un utilisateur, lui permet uniquement d'avoir accès aux onglets de l'interface. Il faut encore déterminer ses droits par rapport aux différentes ressources.

Pour que Sonja Lang puisse modifier et réviser la ressource, il lui faut le rôle _REVISOR_

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm17.png)

Pour que Sonja Lang puisse ajouter des termes en anglais et en Toki Pona, il faut aussi indiquer les compétences linguistiques de l'utilisateur.

Un utilisateur peut ajouter des termes uniquement dans les langues qui lui sont attribuées. Mais il peut le faire sur toutes les ressources qui lui sont associées avec le rôle _REDACTOR_ ou _REVISOR_.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm18.png)

En utilisant le bouton logout, on peut se reconnecter avec l'utilisateur Lang et ajouter des termes en Anglais et en Tokipona. Dés que ces termes sont validés, ils seront visibles par tous les utilisateurs.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm19.png)

En se reconnectant avec l'utilisateur demo, on peut constater que la ressource Toki Pona est accessible.

![mytermadm](https://github.com/olanto/EDUCATION/blob/master/image/myTermAdm20.png)

### Remarques

Si on utilise le système dans le publier sur le Web, on peut tout faire avec l'utilisateur Admin. Il faut cependant ajouter les ressources et les langues à cet utilisateur. Il faut se reconnecter après les modifications pour que ces nouveaux droits soient actifs.



