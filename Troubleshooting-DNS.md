
- **Nom :** Carbonnelle
- **Prénom :** Gaêtan
- **Classe :**  2TL2
- **Date :** 11/12/2023

# Situation 1
## Outils utilisé & leur utilisation dans mon càs 
- __Ifconfig :__ Cette commande permet de voir quel sont toutes les caractéristiques réseau qu’un appareil. Elle permet par exemple de voir à quel IP l’appareil est connecté et s’il en a bien une. _Mon Utilisation :_ j’ai utiliser cette commande pour vérifier si le client1 avait bien reçu une IP valide de la part du serveur DHCP.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/286b786e-87b0-4b8f-8c24-192376295b7d)

- __Ping :__ Cette commande a pour objectif d'analyser la connectivité d'un client au réseau. On peut utiliser la commande ping avec une adresse IP ou une URL et voir s'ils répondent. _Mon Utilisation :_ J’ai utilisé ping pour voir la connective à internet au client, une première fois avec une IP qui a bien fonctionner et une seconde fois avec une URL qui à foiré. 
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/3aa03459-b9c0-4317-9572-81c8952e119e)
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/27a884e9-bdda-4913-810f-9b43f18f4046)

- __dig :__ Cette commande permet de vérifier si un serveur DNS fonctionne correctement avec une URL donnée en paramètre. _Mon Utilisation :_ J’ai utilisé la commande dig sur le client1 avec l'IP du DNS pour vérifier si sa connectivité à internet fonctionnait avec la bonne IP du DNS. On peut voir dans le screen qu’il n’y a aucune erreur avec le : NOERROR
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/31db9ba6-c710-46b1-8eda-7bac93d1636b)

- __Links :__ Cette commande permet d'ouvrir un site web à partir d'une URL en ligne de commande. Cela confirme le bon fonctionnement de la connexion et s'assure que le serveur DNS remplit efficacement son rôle de conversion d'URL en adresse IP. _Mon Utilisation :_ J’ai utiliser cette commande à la fin de ma correction de bug pour être sur que le client1 est connecter à internet.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/5702d3a7-23c0-49fe-8b31-7f99ce692d28)

- Wireshrark : cette application permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Cela facilite la détection d'erreurs dans les protocoles applicatifs. _Mon Utilisation :_ J'ai utiliser wireshark pour analyser les informations que fessait passer le serveur DHCP au client1 et remarquer qu'il y a pas l'adresse IP du serveur DNS.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/1c89c5e8-948e-4be0-837e-7fa62da3e370)

## Symptôme collecté
Après le lancement de la simulation ainsi que du service DHCP et DNS, nous pouvons effectuer un test avec le client1 pour vérifier s'il est effectivement connecté à Internet en utilisant la commande ping avec l'adresse IP 8.8.8.8 ([www.google.com](http://www.google.com/)). Une fois cette étape réussie, nous procéderons à un nouveau test de la connectivité à Internet en utilisant le pigne avec une URL. Cela nécessitera que le client passe par le DNS et donc vérifier son fonctionnement. Malheureusement, cette tentative échoue, indiquant un problème lié au DNS. Afin de déterminer à quel DNS le client1 est connecté, nous pouvons consulter le fichier : _etc/resolv.conf_. En examinant ce fichier, il est notable qu'aucun DNS n'a été attribué, suggérant que le serveur DHCP n'a pas fourni cette information.

## Explication du bug

Dans le but d'analyser ce problème lié au DNS, nous pouvons utiliser Wireshark pour vérifier si le serveur DHCP transmet toutes les informations réseau nécessaires lorsqu'un client fait une demande d'adresse IP donc l’IP du serveur DNS. Pour ce faire, nous devons lancer une capture du réseau avec Wireshrark et refaire une demande d'IP auprès du serveur DHCP (en utilisant la commande _dhclient -r | dhclient_). Après cela, en analysant les données capturées sur Wireshark, on peut effectivement constater que le serveur DHCP ne transmet aucune information concernant le DNS.

## Proposition de solution
Pour résoudre ce problème où le serveur DHCP ne transmet pas l'IP du serveur DNS du réseau, il suffit d'ajouter la ligne suivante : _option domain-name-servers 192.168.0.1;_ dans le fichier _etc/dhcp/dhcpd.conf_, au niveau des informations fournies par le serveur. Cette petite ligne de code permet de dire que l’IP du serveur DNS sur le réseau est 192.168.0.1 .

# Situation 2
## Outils utilisé & leur utilisation dans mon càs 
- Les anciennes commandes de la situation 1
- __nslookup :__ Cette commande permet de récupérer l'IP d'un site à partir d'une URL et vice-versa. Elle est utile pour vérifier si le DNS parvient à trouver l'adresse IP associée à une URL. _Mon Utilisation :_ J'ai employé cette commande sur le client pour vérifier si le serveur DNS pouvait correctement trouver l'adresse IP du site [www.formation.lab](http://www.formation.lab/). Initialement, il indiquait une impossibilité de trouver l'adresse IP, mais suite à ma correction de l'erreur, il était en mesure de le localiser correctement.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/491a5216-eb3b-4a8e-a155-aef5a7b13f5e)
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/960f39c7-69af-4fb8-a372-de06bf7fe53f)

## Symptôme collecté
Après le lancement de la simulation ainsi que des services DHCP, DNS et SOA, j’ai pu réaliser un test rapide avec le client1 pour confirmer sa connexion à Internet et le bon fonctionnement du serveur DNS en utilisant la commande ping avec l'adresse IP [www.google.com](http://www.google.com/). Ensuite, la cliente nous a informé qu'elle n'arrive plus à accéder au site sur l'intranet de l'entreprise. Pour vérifier cela, j’ai effectuer un ping vers le site [www.formation.lab](http://www.formation.lab/), et il semble y avoir effectivement un problème de résolution de cette URL spécifique.
Pour examiner plus en détail les réponses du DNS, j’ai lancer une capture Wireshark sur le réseau et refaire un ping afin d'analyser les réponses du DNS. Après avoir effectué cette opération, il devient apparent que le DNS ne renvoie pas du tout l'adresse IP du serveur contenant l'intranet, mais quelque chose de totalement différent.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/0eade322-43a1-48e8-917d-9630bda108e1)
On peut aussi le voir avec la commande nslookup [www.formation.lab](http://www.formation.lab/) que le serveru DNS ne répond pas avec l’adresse IP du server www de l’intranet:
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/d79b1aea-bd47-4c12-9773-eff97a642c54)

## Explication du bug
Nous pouvons constater ici que le DNS ne nous répond pas du tout avec la bonne adresse IP, comme s'il n'avait pas été configuré pour la zone formation.lab. Une zone qui devrait renvoyer la requête vers le SOA qui dira quel adresse IP répondre.

## Proposition de solution
Pour résoudre ce souci, on va devoir modifier la configuration du serveur DNS pour lui ajouter la zone formation.lab qui va rediriger la requête vers le serveur SOA, afin que celui-ci puisse bien traiter la demande et rendre la bonne adresse IP demandée. Le fichier à modifier est le _etc/bind/resolv.conf_, et nous devons y rajouter ce bout de code qui va indiquer que toute requête vers cette zone sera redirigée vers le SOA qui est en 192.168.0.2 : 
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/1797552c-1a1b-4972-9e9b-3a40c03c2079)
Une fois fait cela, on peut relancer le serveur DNS avec la commande named -g, pour ensuite refaire un ping avec le client vers l’intranet :
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/2a9df8e1-37d3-4dbf-bdb1-ec3724ea44ff)
On peut donc réanalyser la requête avec Wireshrark, et on peut donc voir que le DNS répond bel et bien avec l’IP de sur serveur www de l’intranet.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/dff519a7-bb42-41ff-bddd-3e8a61d5c7cb)
Dans tout cela, il ne faut pas oublier de lancer le serveur SOA avec la commande _named -g_ pour qu'il puisse répondre avec la bonne adresse IP de www au client. Et aussi, une dernière chose, pour que le client puisse effectivement se connecter au site [www.formation.lab](http://www.formation.lab/) de l'intranet, il faut également lancer le serveur www et le configurer comme indiqué dans le TP9.

# Situation 3

## Outils utilisé & leur utilisation dans mon càs:
- Les anciennes commandes de la situation 1 & 2

## Symptôme collecté
Après le lancement de la simulation ainsi que des services DHCP et DNS, en essayant de lancer le serveur SOA, j'ai constaté que la zone formation.lab n'a pas pu se démarrer correctement.
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/99f6bd50-8adc-4dea-8195-3e712026acb0)

## Explication du bug & Proposition de solution
Suite à ce constat, je suis allé voir dans le fichier contenant la zone dans _etc/bind/formation.lab_. Après une rapide comparaison entre les fichiers SOA de nos TP qui fonctionnaient bien et ceux de ce dépannage, j'ai remarqué qu'il y avait quelques erreurs. Il manquait le point après le nom de domaine. Ce point sert à indiquer à la zone que le domaine est terminé. La deuxième correction concerne la ligne _@ IN MX 10 mail_, qu'il faut changer en _@ IN MX 10 mail.formation.lab._ . Il est nécessaire ici de préciser le nom de domaine. 
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/dbc825a6-adde-4082-82bc-17d582c61a4f)
Après ce changement on peut relancer le SOA sans erreur et tester avec le client de ping par exemple www.formation.lab pour confirmer qu’il arrive bel et bien à se connecter à l’intranet:
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/2aaf491b-2866-4afc-b2ea-2d1070164af7)
Où même vérifier si le SOA rend bel et bien la bonne adresse IP à l’URL [www.formation.lab](http://www.formation.lab/) qui est 192.168.0.4 .
![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/d63d1154-8102-46b6-859f-bf936e2427a6)
