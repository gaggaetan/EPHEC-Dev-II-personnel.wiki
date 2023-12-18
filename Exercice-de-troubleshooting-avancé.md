- **Nom :** Carbonnelle
- **Prénom :** Gaêtan
- **Classe :**  2TL2
- **Date :** 11/12/2023

## Enoncé

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  
Récemment, l'administrateur système a été renvoyé suite à une faute grave.  Il semblerait qu'il soit parti en laissant quelques "surprises" dans les configurations.  
Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?  

## Les outils utilisé pour résoudre la situation
- __ping :__ Cette commande a pour objectif d'analyser la connectivité d'un client au réseau. On  peut  utiliser  la  commande  ping  avec  une  adresse  IP  ou  une  URL  et  voir  s'ils répondent. _Mon Utilisation :_ J’ai utilisé ping pour voir la connective au serveur web du réseau (www.woodytoys.lab), qui a fonctionné après quelques modifications dans des fichiers de configurations.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/5256b5b3-1953-4bf6-abef-974dc7b607c9) On peut voir ici que le ping à www.woodytoys.lab à fini à l'adresse IP 192.168.0.4 avec un temps de 0.601 ms

- __nslookup :__ Cette commande permet faire une requête à un DNS avec d'un nom de domaine et recevoir son adresse IP (vice versa). _Mon utilisation_ : J'ai utilisé cette commande analyser à quel IP état envoyer le domaine www.woodytoys.lab depuis le directeur. 
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/d6cace02-64de-4f88-a4f8-6a043cc23655)
on peut voir ici que le DNS à trouver que l'IP pour le nom de domaine www.woodytoys.lab est 192.168.0.4 .

- __netstat :__ Cette commande permet de voir les informations qui se passe sur le réseau. J'ai utilisé le paramètre -a pour afficher les ports TCP et UDP qui sur lequel l'ordinateur est à l'écoute. _Mon utilisation_ : J'ai utilisé cette commande pour voir sur quel port le serveur web était à l'écoute.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/f319c821-b0c5-491b-b9db-f40977596c41)
On peut voir ici que sur le serveur web, le port de http par défaut est sous écoute (port 80)

- __PS :__  Affiche les informations des processus en cours. J'ai ajoute l'argument -A pour voir les processus de tous les utilisateurs. _Mon utilisation_ : J'ai utilisé cette commande pour pouvoir kill le DHCP et le relancer par la suite avec la nouvelle configuration.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/052e3caf-35ce-4512-b6f2-39f8a54663b1)
On peut voir ici que le processus dhcpd sur le serveur dhcp à comme PID 496 ce qui va nous permettre de le kill et relancer de processus avec la nouvelle configuration. 

- __links :__  Cette commande permet d'ouvrir un site web à partir d'une URL en ligne de commande. Cela confirme le bon fonctionnement de la connexion (de la part du DNS, SOA et serveur web). _Mon Utilisation :_ J’ai utilisé cette commande à pour vérifier si mon client sait bien se connecter au site web http://www.woodytoys.lab et http://www . (pour le lien http://www, le directeur va automatiquement ajouter le nom de domaine que lui à donner le dhcp => woodytoys.lab)

- __Wireshark :__ Cette application permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Cela facilite la détection d'erreurs dans protocole et vérifier ce qu'il envoi. _Mon Utilisation :_ j'ai utilisé cela à maintes reprise et je le détail dans le reste du wiki.

- __named-checkzone et named-checkconf :__ Ces commandes permet de vérifier si une zone ou une configuration est bien écrite dans le DNS ou le SOA. _Mon Utilisation :_ je n'ai pas dû utiliser cela dans mon càs.

## Première erreur

Un premier temps, après avoir lancer correctement toutes les machines (DHCP, DNC, DNS, serveur WEB), je vais regarder sur le client avec un _ping www.woodytoys.lab_ si celui si le serveur web est déjà joignable 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/91763fdb-1999-462d-b786-3fddf028f1ab)

Malheureusement non, mais on peut voir ici grâce au ping que le DNS considère comme adresse du serveur WEB 192.168.0.7 alors qu'il est normalement en 192.168.0.4 . on peut confirmer que le serveur DNS nous passe la mauvaise zone avec un _nslookup_ qui va uniquement faire une requête DNS pour savoir quel est l'IP du nom de domaine _www.woodytoys.lab_ . On peut analyser cela avec une trace wireshark au niveau du SOA sachant que la zone _woodytoys.lab_ se trouve la bas.

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/3ba75fc9-cb77-4d66-bbcf-507f347cfb23)

Cette trace, nous dit que le DNS va demander au SOA en 192.168.0.2 quel est IP Pour ce nom de domaine : _www.woodytoys.lab_ et celui-ci va répondre avec ce qu'il a comme informations dans ses fichiers de zone, donc 192.168.0.7. Pour régler ce soucis, on va aller dans le fichier de configuration de zone de celui-ci en _/ect/bind/woodytoys-lab.zone_ pour changer l'adresse IP du serveur web.

Une fois cela fait on peut redémarrer le SOA et aussi le résolveur pour qu'il supprime ce qu'il a enregistré comme exemple l'IP de 192.168.0.7 pour _www.woodytoys.lab_ . On peut donc refaire un _nslookup www.woodytoys.lab_ depuis le directeur et on voit sur la trace Wireshrark au niveau du SOA qu'il renvois bien la bonne IP du server WEB 192.168.0.4 .

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/5f1f7930-0d71-4a61-ae18-34ffafcc7fb9)

La trace Wireshrark utiliser ici est le N°1 et le lien vers celle ci se trouve à la fin du wiki

## Seconde erreur
Dans un second temps nous pouvons retourner chez le directeur et effectuer la commande _links http://www.woodytoys.lab_ malheureusement celui-ci répond par une connexion refusé. Si nous analysons le tout sur Wireshrark, on peut voir que le directeur tente de communiquer sur le port 80 alors que celui-ci n'est pas en train d'écouter, c'est pourquoi un répond avec un RST ACK est renvoyer pour dire que la connections est dirrectement fermé.

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/7c577b90-7a3a-48bc-9c37-6a24f7d0a6d0)

Pour régler ce soucis de port qui écoute on peut aller dans la configuration du serveur WEB et faire en sorte qu'il écoute sur le port 80 et non _localhost:80_ qui signifie que ce port est à l'écoute sur le port 80 des paquet qui sont envoyer par lui-même, comme il était été défini à la base.

Une fois fait cela, on peut relancer le serveur WEB avec la commande _apache2ctl start_ et refaire la commande _links http://www.woodytoys.lab_ avec le directeur qui celle ci va marcher. On peut vérifier sur le serveur web avec la commande _netstat -an_ sur quel port il est en train d'écouter, on va bien y retrouver le port 80 : 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/58119f18-e014-4d62-9ec4-23d413b408a9)

La trace Wireshrark utiliser ici est le N°2 et le lien vers celle ci se trouve à la fin du wiki

## Troisième erreur

Maintenant que l'on peut aller le sur site www.woodytoys.lab depuis le directeur, celui-ci nous avait demander d'aussi pouvoir y aller en tapant l'url _htpp://www_ . Lors du test de celle ci on va écouter avec Wireshrark ce que le directeur envois comme requête et comme réponse. Une fois Wireshrark lancé , on va tester ce que le directeur veut, avec la commande _links htpp://www_ en ligne de commande. Malheureusement cela ne marche pas et on peut lire qu'il n'a pas trouver d'host. Pour analyser cela plus concrètement, on peut regarder dans Wireshrark ce qu'il à envoyer et reçu comme requête.

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/1d40e69a-ebd7-4470-9dbd-3c5e71118430)

Après de nombreuse requête au DNS pour résoudre la requête le serveur DNS va répondre avec un serveur Failure qui veut dire qu'il n'a pas réussi à trouve ce qui est demandé. mais lorsque nous analysons de plus près ce paquet, on peut voir que le client à fait une requête pour le domaine _www.woodytoys.__t__ab_ alors que nous avons fait une requête pour seulement _www_ . Cela veut dire que le client à automatiquement rajouter le _woodytoys.__t__ab à la suite. En sachent que pour que la requête réussisse, on devrait plutôt y rajouter _woodytoys.__l__ab_ . On sait aussi que toutes les informations sur le réseau que le directeur reçoit vient du DHCP, et c'est donc chez lui qu'il faut aller modifier cette mauvaise information qu'il envoie.

Pour faire cela, on doit aller sur le fichier de configuration du dhcp qui se situe en _ect/dhcp/dhcpd.conf_ et modifier le _t_ en _l_ au niveau du nom de domaine distribuer. ![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/0d265ba4-936b-4331-ae27-84581946e801) Une fois cela fait, on peut redémarrer le DHCP en 'killant' le procès dhcpd en court (on retrouve le PID avec la commande _ps -A_ ) pour ensuite faire la commande dhcpd pour démarrer le dhcp.

Pour continuer on doit réinitialiser du côte client les informations qu'il a reçu de l'ancien dhcp avec la commande _dhclient -r | dhclient_ . ¨Pour finir, le directeur va retenter de lancer la commande _links htpp://www_ qui va ici fonctionner. On peut aussi le voir avec la requête qu'envois le directeur dans wireshark que le dhcp répond correctement avec IP du serveur WEB (192.168.0.4) car la requête avec le bon à maintenant le bon nom de domaine.

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/83b1288b-e8ee-4180-a196-81b47dfa6bdd)

Le serveur WEB va autoriser qu'une requête www soit utiliser, car dans sa configuration on peut utiliser cette abréviation alias ci pour récupérer les fichiers html :

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/b157d216-0873-48eb-bfec-9cb4ad7138e2)

La trace Wireshrark utiliser ici est le N°3 et 4, le lien vers celle ci se trouve à la fin du wiki



## Lien des traces : 

https://github.com/gaggaetan/EPHEC-Dev-II-personnel/tree/514beef54763b17931dbc195446dbf9fc8afe371/trace%20wireshark
