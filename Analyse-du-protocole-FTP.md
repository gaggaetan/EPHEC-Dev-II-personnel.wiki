nom : Gaëtan
prénom : Carbonnelle
date : 13/12/2023


## Qu'est ce que le protocole FTP ?
Le protocole FTP (File Transfert Protocol) permet de transférer des fichier entre un client et un serveur et va opérer sur la couche application. Celui ci va utiliser TCP/IP pour faire passer des informations de manière fiable à travers le réseau en plein texte. Plus concrètement pour pouvoir parler entre le client et le serveur, ceux ci vont utiliser 2 ports. Un qui servira à lancer les commandes pour se connecter,... et l'autre pour faire passer les données. Ces deux ports sont par défaut le 21 (commande) et le 20 (données) en mode actif, mais il existe aussi le mode passif ou lors de la connexion au serveur, celui ci va proposer un autre port qui permettrait de passer derrière un par feu potentiel.

Pour se connecter avec le protocole FTP à un serveur distant, nous devons utiliser la commande _FTP serv-Name/IP_ . Le serveur répondre avec une numéro qui indiquera si la connexion à fonctionner : 220 si la connexion est bien établie et 530 pour une connexion qui n'a pas pu s'établir.
Ensuite, nous devons nous connecter avec notre nom avec la commande _Name (serv-Name/ip:nom): nom_ en cas de mots de passe nescaire le serveru répondra avec le code 331 pour nous le préciser. Cela, on utiliser la commande _Password: password_ et le serveur répondra 230 si le mots de passe est juste ou bien 430 si celui est incorect. voici un exemple de connexion a au serveur ftp.woodytoys.lab : 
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
Suite à notre connexion, nous pouvons voir que la console nous propose d'exécuter des commandes après le _ftp>_, parmi les nombreuses commande on peut retrouver par exemple _MKD dir-nom_ pour créer un nouveau répertoire, _PUT file-adresse_ pour transférer un fichier situer sur le client au serveur, _GET file-adresse_ pour récupérer un fichier qui se trouve sur le serveur vers le client, _QUIT_ pour mettre fin à la connexion FTP et _bye_ pour quiter l'interpréteur FTP chez le client. si vous voulez en savoir plus sur les commande disponible voici un site avec toutes les commandes disponibles en FTP : [ici](https://www.ionos.fr/digitalguide/serveur/know-how/commandes-ftp/)

Aussi non, nous avons de nos jours des clients qui facilite l'utilisation du protocole FTP pour nous humain affin de ne pas devoir retenir les toutes commandes FTP par cœur. Un de ceux ci est par exemple FileZilla qui propose une utilisation facile a prendre en main et ou l'on peut voir les requetés faite au client.

si vous voulez en savoir plus sur ce que veulent dire les numéros d'erreur ou de fonctionnement que le serveur et protocole FTP pourrait renvoyer, voici sur le site Wikipédia une liste assez complète sur ce sujet :  [ici](https://fr.wikipedia.org/wiki/Liste_des_codes_des_r%C3%A9ponses_d%27un_serveur_FTP)



## Son histoire
Le protocole FTP à été développer lors des année 1970-1971 par un étudiant pour facilité le transfert de fichier entre les ordinateurs. Mais il faudra attendre 1973 où les spécification initiale du protocole seront publié au grand public. Suite à cela le protocole aura droit à de nombreuses mise à jour pour répondre au besoins changeant au fur et a mesure des années. En 1994, nous auront droit à l'apparition de du protocole SFTP et FTPS qui sont des évolution du protocole FTP qui permet de transmettre des fichier de manière crypté en toute sécurité. 

La popularité du protocole se créera au fils de années grâce a l'utilité de celui ci.
(Les informations de cette partie on été trouvé par ChatGPT, car il à du naviguer sur nombreux site pour résumer l'histoire du protocole FTP et que donc sa fiabilité est suffisante et complète pour lui demander ce qu'il "sait")

## Analyse du protocole avec Wireshrark
Dans le but de mieux comprendre comment fonctionne le protocole FTP, je propose d'analyser celui ci avec Wireshrark en sachant que j'ai déja expliquer son fonctionnement basique dans la première partie.
Pour cela on va lancer une capture Wireshrark et puis analyser ce qu'il se passe après chaque commande.

Pour commencer, on va devoir se connecter au serveur en FTP avec la commande _FTP ftp.mcafee.com_ : 
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/4b70ecb7-4704-4b9d-9184-53357ba92550)
Ici, dans Wireshrark, nous pouvons analyser plusieurs choses, premièrement, le protocole Utiliser bel et bien le protocole TCP avec les requetés SYN, SYN ACK et ACK. Ensuite le serveur va nous répondre avec le texte que le client à reçu, mais la chose la plus importante qu'il va recevoir est le numero 220 qui signifie au client que la connexion s'est bien établie.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/64a1d031-7b33-45d5-9e18-6930d25ad778)

Suite à cela le client va tenter de se connecter avec son user avec la commande _Name (ftp.mcafee:...): Anonymous _ : 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/1fb84404-a98a-460f-9222-7e6c8395a3ed)

On peut ici analyser dans Wireshrark que le client va toujours discuter en TCP pour se connecter avec son nom au serveur. On voir sur la trame 10 les information que le client envois au serveur pour se connecter ( _USER anaonymous_ ). ici le serveur va répondre avec le code 331 et le texte _pleas specify password_ . le code 331 veut dire que pour se connecter à cet utilisateur, il a besoin d'un mots de passe.

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/9d5522f7-bfb8-47a8-9463-6f03e3c4dc17)

Pour inscrire le mot de passe, le client va utiliser la commande _password ...._ :

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/84d9d34e-7bd8-4f9d-9ecc-e3dd8f5ef7da)

Ici la trace Wireshrark nous permet de voir la requête que le client fait avec le mots de passe qui est visible, cela est une grosse faille de sécurité. et le serveur va répondre avec le code 230 pour dire au client qu'il à bien réussi à se connecter.

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/28803af7-fa9c-429d-87b7-208b8a83d132)

¨Pour analyser plus facilement et uniquement les échange du protocole FTP dans la trace, on peut utiliser la fonctionalité _follow_ de wireshark pour voir tout le contenu des échanges : 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/3b11ed71-c7ce-4ec8-ac65-d91fe13d0910)


## FTPS et SFTP

comme vous avez pu le voir, le avec l'analyse Wireshrark ci dessous, le protocole FTP n'est pas du tout sécuriser et crypter. On même pu y retrouver le mots de passe du user que le client avait indiquer dans la requête vers le serveur sur Wireshrark. c'est pourquoi, vers les années 1994, deux sous protocoles de FTP on fiat leur apparition : SFTP et FTP

## bibliographie

