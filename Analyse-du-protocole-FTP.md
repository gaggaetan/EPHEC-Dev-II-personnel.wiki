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

## Analyse du protocole di côte client et Wireshrark

## FTPS et SFTP