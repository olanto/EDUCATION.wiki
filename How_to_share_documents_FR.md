# Comment partager des documents? 

Avant de commencer à utiliser les logiciels, il convient de régler les partages entre l'ordinateur hôte (Windows, Mac, Linux, ...) et la machine virtuelle.

Dans le menu périphérique de la machine virtuelle (VM), on trouve un ensemble d'items permettant de régler ce partage.

### Partage du presse-papier

En acceptant le partage bidirectionnel, on peut copier/coller des contenus dans le presse-papier

![clipboard share](https://github.com/olanto/EDUCATION/blob/master/image/share1.png)

### Utilisation du glisser/déposer

En acceptant le partage bidirectionnel, on peut glisser/déposer des documents dans la VM (sélectionner un document et le glisser dans un dossier (ou sur le bureau) de la VM.
Dans le dossier _documents _de la VM, on trouve un sous-dossier _my_documents_, c'est une bonne pratique de mettre tous les documents importés dans ce dossier. En cas de mise à jour de la VM, il sera possible de sauvegarder ce dossier et de ré-importer une nouvelle VM. 

![drag and drop](https://github.com/olanto/EDUCATION/blob/master/image/share1.png)

### Partager un dossier de l'environnement hôte

Ceci permet de partager un dossier qui se trouve dans l'environnement hôte (A nouveau en cas de mise à jour de la VM, ce dossier restera intact).

Ce partage se fait en deux étapes. La première consiste à définir quel dossier est partagé dans l'environnement hôte, en utilisant l'item _Réglage des dossiers partagés..._.

Ensuite, il convient d'éditer (ou ajouter) un dossier partagé. Celui-ci possède un nom _olantoVBOX_ et un chemin vers un dossier de l'hôte. voir image suivante pour les détails des paramètres.

![define host share](https://github.com/olanto/EDUCATION/blob/master/image/sharefolder.png)

La deuxième étape consiste a associer le partage à un dossier. Dans le dossier _documents _de la VM, on trouve une commande _Start Sharing_ qui effectue cela. Exécutez cette commande. Le dossier synchronisé est _ShareWithHost_. En ouvrant ce dossier, vous devez voir les documents du dossier partagé sur l'hôte.

![define client share](https://github.com/olanto/EDUCATION/blob/master/image/sharefolderclient.png)

### Autres moyens

* Associer une clé USB à la VM; Dans le menu périphérique de la machine virtuelle (VM), l'item _périphérique USB_ permet de capturer des médias connectés sur un port USB. En le connectant à la VM, il est déconnecté de l'hôte.

* Utiliser DropBox; dans la VM, le client DropBox est déjà configuré.



