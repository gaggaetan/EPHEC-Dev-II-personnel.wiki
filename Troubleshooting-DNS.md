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
Après le lancement de la simulation ainsi que du service DHCP et DNS, nous pouvons effectuer un test avec le client1 pour vérifier s'il est effectivement connecté à Internet en utilisant la commande ping avec l'adresse IP 8.8.8.8 ([www.google.com](http://www.google.com/)). Une fois cette étape réussie, nous procéderons à un nouveau test de la connectivité à Internet en utilisant le pigne avec une URL. Cela nécessitera que le client passe par le DNS et donc vérifier son fonctionnement. Malheureusement, cette tentative échoue, indiquant un problème lié au DNS. Afin de déterminer à quel DNS le client1 est connecté, nous pouvons consulter le fichier : etc/resolv.conf. En examinant ce fichier, il est notable qu'aucun DNS n'a été attribué, suggérant que le serveur DHCP n'a pas fourni cette information.

## Explication du bug

Dans le but d'analyser ce problème lié au DNS, nous pouvons utiliser Wireshark pour vérifier si le serveur DHCP transmet toutes les informations réseau nécessaires lorsqu'un client fait une demande d'adresse IP donc l’IP du serveur DNS. Pour ce faire, nous devons lancer une capture du réseau avec Wireshrark et refaire une demande d'IP auprès du serveur DHCP (en utilisant la commande dhclient -r | dhclient). Après cela, en analysant les données capturées sur Wireshark, on peut effectivement constater que le serveur DHCP ne transmet aucune information concernant le DNS.

## Proposition de solution
Pour résoudre ce problème où le serveur DHCP ne transmet pas l'IP du serveur DNS du réseau, il suffit d'ajouter la ligne suivante : option domain-name-servers 192.168.0.1; dans le fichier etc/dhcp/dhcpd.conf, au niveau des informations fournies par le serveur. Cette petite ligne de code permet de dire que l’IP du serveur DNS sur le réseau est 192.168.0.1 .

# situation 2

