A la suite de ma tentative de rendre mon gros projet en "app-oo – Application Orienté-Objet" executable, j'ai eu beaocup de soucis comme par exemple : avec l'origine des fichers, les sockets qui fonctionnait plus,... .Suite à cela j'ai donc décider tenter de rendre mon projet en ligne de commande exécutable et cela fonctionner du premier coup et avec la commande la plus basique. c'est pourquoi je vais vous présenter mon projet en ligne de commande exécutable.

Le lien vers la vidéo de l'exécutable en action : [ici](https://ephec.sharepoint.com/:v:/r/sites/enregistrement796/Documents%20partages/General/Recordings/R%C3%A9union%20dans%20%C2%AB%C2%A0General%C2%A0%C2%BB-20231219_035737-Enregistrement%20de%20la%20r%C3%A9union.mp4?csf=1&web=1&e=zEgLsj&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

Qu'est ce que PyInstaller ? PyInstaller est un package python qui permet de de rendre un fichier/programme python en un exécutable et de automatiquement le traiter la dépendance des applications (package/python et leur versions). Il va aussi permettre gérer son exécution sur différent OS comme linux et Windows.

Pour Expliquer comment fonctionne PyInstaller, je vais commencer par expliquer quel commande utiliser pour faire d'un projet un exécutable et quel sont ses paramètres possible. Pour Finir par expliquer ce que PyInstaller crée comme fichier lors de son exécution.

Pour commencer, après avoir installer PyInstaller, on peut dirrectement rendre un ficher main.py exécutable avec la commande `pyinstaller main.py`. Cette commande va créer un exécutable du fichier main.py dans un dossier _Dist/main.exe_.

Dans les principaux paramètre que l'on peut mètre à cette commande, on retrouve :
- __--onefile__ : Qui permet d'avoir tout les fichiers nécessaire à l'exécution de l'exécutable dans un seul fichier exécutable (cela facilite le transport de cet exécutable)
- __--windowed__ : Qui permet de lancer l'exécutable sans passer la phase d'ouverture d'une console visuelle, cela est utile pour les applications avec une interface graphique.
- __--icon__ : Permet de ajouter une icone personnalisable à l'exécutable
- __--add-data__ : Pour inclure des fichiers de données externe nécessaire au fonctionnement du programme. Il fonctionne avec des "" et un ; au centre des guillemets, avant le ; nous avons le chemin vers le fichier que nous voulons inclure et après, nous avons l'endroit ou l'exécutable va stocker l'information après la création de l'exécutable. (on utilise souvent le point pour représenter la destination relative à l'executable). Voici un exemple : `--add-data "donnees.txt;."` où l'on va récupère le document donnees.txt qui est au même niveau que le fichier main.py pour se stoker ensuite au même emplacement dans l'exécutable.
- __-v__ : Permet d'indiquer la version du programme.
De nombreux autres paramètre bien spécifique se trouve dans la librairie du package : [ici](https://pyinstaller.org/en/stable/usage.html)

Aussi non, lors que l'exécutions de la commande `pyinstaller nom_du_fichier.py` on peut voir que de nombreux fichiers et de dossiers sont générer. Parmi ceux là, nous en avons 3 principaux : 
- Premièrement nous avons le dossier _build_, ce fichier va être utiliser comme espace de travail temporaire à la création de l'exécutable.
- Deuxièmement, nous aurons le fichier _dist_ qui va contenir le l'exécutable qui à été générer.
- Troisièmement, nous allons avoir un ficher _<nom du qui est transformait en exécutable>.spec_ qui va contenir tous les paramètres que le package pyinstaller à suivi pour créer l'exécutable.