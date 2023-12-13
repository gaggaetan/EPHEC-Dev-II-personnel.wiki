**Nom :** Gaëtan

**Prénom :** Carbonnelle

**Date :** 13/12/2023


## Qu'est ce que le protocole FTP ?
Le protocole FTP (File Transfert Protocol) permet de transférer des fichiers entre un client et un serveur et va opérer sur la couche application. Celui ci va utiliser TCP/IP pour faire passer des informations de manière fiable à travers le réseau en plein texte. Plus concrètement pour pouvoir parler entre le client et le serveur, celui ci va utiliser 2 ports. Un qui servira à lancer les commandes pour se connecter,... et l'autre pour faire passer les données. Ces deux ports sont par défaut le 21 (commande) et le 20 (données) en mode actif, mais il existe aussi le mode passif ou lors de la connexion au serveur, celui ci va proposer un autre port qui permettrait de passer derrière un par feu potentiel.

Pour se connecter avec le protocole FTP à un serveur distant, nous devons utiliser la commande _FTP serv-Name/IP_ . Le serveur répondra avec une numéro qui indiquera si la connexion à fonctionner : 220 si la connexion est bien établie et 530 pour une connexion qui n'a pas pu s'établir.
Ensuite, nous devons nous connecter à notre utilisatuer, avec la commande _Name (serv-Name/ip:nom): nom_ en cas de mots de passe nécessaire pour cet utilisateur, le serveur répondra avec le code 331 pour nous le préciser. Pour pouvoir mettre notre mot de passe, on va utiliser la commande _Password: password_ et le serveur répondra 230 si le mots de passe est juste ou bien 430 si celui est incorrect. Voici un exemple de connexion a au serveur ftp.woodytoys.lab : 
```
rout@user> ftp ftp.woodytoys.lab
Connected to ftp.woodytoys.lab.
220 pluto FTP server ready.

rout@user> Name (ftp.woodytoys.lab:gaetan): gaetan
331 Password required for gaetan:

rout@user> Password: test123
230 User gaetan logged in.

ftp>
```
Suite à notre connexion, nous pouvons voir que la console nous propose d'exécuter des commandes après le _ftp>_ . Parmi les nombreuses commande on peut retrouver par exemple _MKD dir-nom_ pour créer un nouveau répertoire, _PUT file-adresse_ pour transférer un fichier situer sur le client au serveur, _GET file-adresse_ pour récupérer un fichier qui se trouve sur le serveur vers le client, _QUIT_ pour mettre fin à la connexion FTP et _bye_ pour quitter l'interpréteur FTP chez le client. Si vous voulez en savoir plus sur les commande disponible voici un site avec toutes les commandes disponibles en FTP : [ici](https://www.ionos.fr/digitalguide/serveur/know-how/commandes-ftp/)

Aussi non, nous avons de nos jours des clients qui facilite l'utilisation du protocole FTP pour nous humain affin de ne pas devoir retenir les toutes commandes FTP par cœur. Un de ceux ci est par exemple FileZilla qui propose une utilisation facile a prendre en main et ou l'on peut voir les requetés faite par le client au serveur (donc aussi comprendre ce que nos action ont comme impacte sur les requêtes faite au serveur).

Si vous voulez en savoir plus sur ce que veulent dire les numéros d'erreur ou de fonctionnement que le serveur et protocole FTP pourrait renvoyer, voici sur le site Wikipédia une liste assez complète sur ce sujet :  [ici](https://fr.wikipedia.org/wiki/Liste_des_codes_des_r%C3%A9ponses_d%27un_serveur_FTP)


## Son histoire
Le protocole FTP à été développer lors des année 1970-1971 par un étudiant pour faciliter le transfert de fichier entre les ordinateurs. Mais il faudra attendre 1973 où les spécification initiale du protocole seront publié au grand public. Suite à cela le protocole aura droit à de nombreuses mise à jour pour répondre au besoins changeant au fur et a mesure des années. En 1994, nous auront droit à l'apparition de du protocole SFTP et FTPS qui sont des évolution du protocole FTP qui permet de transmettre des fichiers et informations en toute sécurité de manière crypté. 

La popularité du protocole se créera au fils de années grâce a l'utilité de celui ci.

(Les informations de cette partie on été trouvé par ChatGPT, car il à du aller naviguer sur nombreux site pour résumer l'histoire de ce protocole et que donc sa fiabilité est suffisante et complète pour lui demander ce qu'il "sait". Je l'ai utiliser avec ce prompt : _Quel est l'histoire du protocole FTP ?_ , et un résultat donnée avec ces dates en tant que Bullet point avec leur explication : 1970-1971, 1973, 1980, 1985  et 1994)

## Analyse du protocole avec Wireshrark
Dans le but de mieux comprendre comment fonctionne le protocole FTP, je propose d'analyser celui ci avec Wireshrark en sachant que j'ai déja expliquer son fonctionnement basique dans la première partie.
Pour cela on va lancer une capture Wireshrark et puis analyser ce qu'il se passe après chaque commande.

Pour commencer, on va devoir se connecter au serveur en FTP avec la commande _FTP ftp.mcafee.com_ : 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/4b70ecb7-4704-4b9d-9184-53357ba92550)

Ici, dans Wireshrark, nous pouvons analyser plusieurs choses, premièrement, le protocole Utiliser bel et bien le protocole TCP avec les requêtes SYN, SYN ACK et ACK. Ensuite le serveur va nous répondre avec un texte qui sera afficher au client pour lui dire que la connexion à bien réussi. Mais la chose la plus importante qu'il va recevoir est le numéro 220 qui signifie au client que la connexion s'est bien établie.

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/64a1d031-7b33-45d5-9e18-6930d25ad778)

Suite à cela le client va tenter de se connecter à son user avec la commande _Name (ftp.mcafee:...): Anonymous _ : 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/1fb84404-a98a-460f-9222-7e6c8395a3ed)

On peut ici analyser dans Wireshrark que le client va toujours discuter en TCP pour se connecter avec son nom au serveur. On voir sur la trame 10 les informations que le client envois au serveur pour se connecter ( _USER anaonymous_ ). ici le serveur va répondre avec le code 331 et le texte _please specify the password_ . Le code 331 veut dire que pour se connecter à cet utilisateur, il a besoin d'un mots de passe.

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/9d5522f7-bfb8-47a8-9463-6f03e3c4dc17)

Pour inscrire le mot de passe, le client va utiliser la commande _password ...._ :

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/84d9d34e-7bd8-4f9d-9ecc-e3dd8f5ef7da)

Ici la trace Wireshrark nous permet de voir la requête que le client fait avec le mots de passe qui est visible, cela est une grosse faille de sécurité. et le serveur va répondre avec le code 230 pour dire au client qu'il à bien réussi à se connecter.

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/28803af7-fa9c-429d-87b7-208b8a83d132)

Pour analyser plus facilement et uniquement les échange du protocole FTP dans la trace, on peut utiliser la fonctionalité _follow_ de wireshark pour voir tout le contenu des échanges : 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/3b11ed71-c7ce-4ec8-ac65-d91fe13d0910)


## FTPS et SFTP

Comme vous avez pu le voir avec l'analyse Wireshrark ci dessus, le protocole FTP n'est pas du tout sécuriser et crypter. On même pu y retrouver le mot de passe du user que le client avait indiquer dans la requête vers le serveur. c'est pourquoi, vers les années 1994, deux sous protocoles de FTP on fait leur apparition : SFTP et FTP

FTPS (File Transfert Protocol Secure) fonctionne exactement la comme FTP à la seule différence que celui ci va être chiffré avec SSL ou TLS. Pour effectuer ce chiffrage, le client peut demander au client de chiffrer le tout avec ces commandes _AUTH TLS_ ou _AUTH SSL_ ou _PROT P_ . On peut aussi utiliser le port 990 sur le serveur pour chiffrer automatiquement la demande de FTP.

SFTP (Ssh File Transfert Protocol) va fonctionner un peu autrement, celui ci va fonctionner sur le principe d'un tunnel chiffrer en SSH. Pour cela le seul port utiliser sera le 22, qui est celui par défaut de SSH. Et donc les commandes et transfert de fichier se font par le le tunnel SSH en même temps sur le même port.

En conclusion, la faiblisses du FTP qui est la sécurité des données à été régler par le protocole FTPS et SFTP qui sécurise les données et est plus facile à configurer d'un point de vue sécurité(par feux,.. ) car il sont prévu pour.

## Bibliographie

- _Connexion à un système distant (ftp ) - Guide d'administration système : Services réseau. (s. d.). Moved. [https://docs.oracle.com/cd/E24843_01/html/E22298/remotehowtoaccess-14.html#:~:text=La%20commande%20ftp%20ouvre%20l,avec%20son%20système%20de%20fichiers.](https://docs.oracle.com/cd/E24843_01/html/E22298/remotehowtoaccess-14.html#:~:text=La%20commande%20ftp%20ouvre%20l,avec%20son%20syst%C3%A8me%20de%20fichiers.)_
- _IT-Connect. (2021, 28 janvier). FTP, SFTP et FTPS pour les débutants [Vidéo]. YouTube. https://www.youtube.com/watch?v=FZ8TyOUSQMI_
- _L'équipe éditoriale IONOS. (2023, 6 juillet). Commandes FTP : les 25 commandes FTP les plus importantes et leur utilisation. IONOS Digital Guide. https://www.ionos.fr/digitalguide/serveur/know-how/commandes-ftp/_
- _Usama, A. (2020). Using Wireshark to Examine FTP Traffic. Linux Hint. https://linuxhint.com/examine-ftp-wireshark/_
- _Contributeurs aux projets Wikimedia. (2002, 8 octobre). File Transfer Protocol — Wikipédia. Wikipédia, l'encyclopédie libre. https://fr.wikipedia.org/wiki/File_Transfer_Protocol_
- _Contributeurs aux projets Wikimedia. (2013, 28 novembre). Liste des codes des réponses d'un serveur FTP — Wikipédia. Wikipédia, l'encyclopédie libre. [https://fr.wikipedia.org/wiki/Liste_des_codes_des_réponses_d'un_serveur_FTP](https://fr.wikipedia.org/wiki/Liste_des_codes_des_r%C3%A9ponses_d'un_serveur_FTP)_
- _Pourquoi utiliser SFTP et FTPS au lieu de FTP - IONOS Assistance. (s. d.). IONOS Assistance. [https://www.ionos.fr/assistance/hebergement/configurer-et-gerer-lacces-ftp/pourquoi-utiliser-sftp-et-ftps-au-lieu-de-ftp/#:~:text=SFTP%20et%20FTPS%20-%20Les%20alternatives%20FTP%20sécurisées&amp;text=FTPS%20est%20donc%20une%20évolution,tunnel%20SSH%20chiffré%20par%20TLS.](https://www.ionos.fr/assistance/hebergement/configurer-et-gerer-lacces-ftp/pourquoi-utiliser-sftp-et-ftps-au-lieu-de-ftp/#:~:text=SFTP%20et%20FTPS%20-%20Les%20alternatives%20FTP%20s%C3%A9curis%C3%A9es&amp;text=FTPS%20est%20donc%20une%20%C3%A9volution,tunnel%20SSH%20chiffr%C3%A9%20par%20TLS.)_
- _ChatGpt. (s. d.). ChatGpt. https://chat.openai.com/_ (Uniquement la partie histoire du doc) 
