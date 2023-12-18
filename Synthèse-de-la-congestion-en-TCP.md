# Qu'est-ce que la congestion d'un réseau ?

La congestion d'un réseau dissigne une détérioration d'un réseau sur sa rapidité à faire passer des paquets et à les amener à sa destination. La détérioration du réseau peut se signaler sur la perte de paquet réseau ou encore de ralentissement dans la transmission dû à un encombrement/surcharge du trafic. Ces soucis peuvent arriver dû à une bande passante trop petite pour le nombre d'utilisateurs, des routeurs trop lent par rapport à la quantité de paquet qu'il doit router,..

Pour résoudre ce soucis, de nombreux protocoles ont mis des choses en place pour éviter ce soucis et toujours communiquer en toute fluidité sur le réseau. Pour montrer cela nous allons analyser le protocole TCP et ses différentes façons d'éviter la congestion.

# TCP et la congestion d'un réseau

Comme dit plus haut, le protocole TCP a mis en place de nombreuses façons d'éviter la congestion sur en réseau. Nous allons ici passer en revue les 4 logiques qui sont mis en place par TCP pour éviter la congestion : Slow start,  congestion Avondance, fast retransmit et fast recovery.

## Slow start & congestion Avondance :
Nous allons dans cette partie parler de slow start et de la congestion Avondance qui sont 2 phases d'envois du nombre de paquets que TCP envois. Plus concrètement, chaque connexion TCP va commencer par une phrase de slow start. 

La phases Slow start de TCP permet après le "hand Shake" (SYN, SYNACK et SYN) à l'ouverture de la liaison de définir la quantité de paquet qu'il va pouvoir envoyer à la suite. Pour cela, lors du "hand Shake", les deux appareils se seront partager la plus grand taille qu'un MSS (= paquet) peut faire pour eux. Pour ensuite un envoyer un nombre X de MMS au client. Le nombre de MMS envoyer est défini par la valeur du cwnd qui vaut :
- cwnd = 2 si SMSS > 2190 octets
- cwnd = 3 si 1095 octets < SMSS <= 2190 octets
- cwnd = 4 si SMSS <= 1095 octets
Donc en conclusion au plus le nombres d'octets maximum dans un paquet est petit au plus on va envoyer de paquets différent en un coup au client au premier envois.

### Slow start
Une fois défini le nombre de paquet que l'on va envoyer et de données par paquet pour la première fois, l'algorithme du slow start va prendre le relais. Pour cela une fois les x MMS  envoyer, le client va dire par un ACK ou plusieurs ACK s'il a tout bien reçu. Si ce ACK est positif, alors le nombre de données (cwnd) envoyer va doubler et pour le prochain envois. Cela veut donc dire que nous aurons plus de paquets MMS à envoyer. Tout ceci va continuer jusqu'à ce que le client signifie par un ACK qu'il n'a pas réussi à recevoir/traiter tous les paquets à temps (donc il y a de la congestion), à partir de ce moment-là, on va diviser le nombre de données (cwnd) par deux pour revenir à la dernière situation qui avait fonctionné pour ensuite passer en mode congestion Avondance. Une autre raison pour laquelle on passerait en mode Congestion Avoidance est lorsque nous dépassons le seuil de ssthresh. Le seuil ssthresh est un nombre défini par le SYN/ACK lors du "hand shake" qui définit le nombre maximum d'informations que le slow start peut passer avant de passer en  Congestion Avoidance. (cela évite une congestion du réseau par un seul utilisateur)

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/dbb52cc9-ad89-4c47-99ab-9eaf580d9324)



Voilà une explication avec une trace Wireshrark :
Pour commencer, nous avons, le "hand Shake aux trois première lignes. Pour ensuite avoir les 9 premiers paquets d'informations qui vont partir vers le client :

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/a4784e16-8e1d-4065-a115-fc28c214fdbd)

Une fois ces 9 paquets bien arriver, le client va envoyer des ACK pour dire qu'il a bien tout reçu : 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/9e693769-9d45-4892-831f-2e802189b538)

Donc le client va envoyer 2 fois plus d'informations qu'avant avec 16 paquets :

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/0d9c2a1c-f5e1-41b8-ba1d-7c5d0f1d5cb3)

Pour plus de détail : entourer en rouge, nous pouvons voir le nombre de informations qui sont transmise, et en jaune fluo c'est la colonne du nombre de données qui n'ont pas encore été validé. Pour explication à la fin de la première image/transmission on peut voir qu'il y a 12174 informations qui n'ont pas encore été confirmer. Suite à cela le ACK (image N°2) vient les confirmer toutes (de la trame 5001 à 55381), cela va faire en sorte que le prochain envois d'information peut commencer avec 2 fois plus de données. Ce qui va donner l'image N°3. 


### Congestion Avondance
Comme dit plus tôt, une fois un paquet perdu ou bien le ssthresh dépassé, nous allons pouvoir passer à la phase de congestion Avondance. Cette phase va faire en sorte de toujours augmenter le nombre d'informations de manière linéaire et non exponentiellement comme le fait slow start : 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/ecde014f-a2c3-47b9-a715-d87e3b4939ff)

En cas de perte de paquet, il y a deux options possible. L'appareil qui envoie les données aura le droit de décider l'option qu'il veut. Concrètement, il a le choix entre recommencer avec le slow start après la perte d'un paquet, pour être sûr de recommencer avec le moins de paquet possible. Sa deuxième option est de légèrement descendre le ssthresh qui est ajusté en cas de détection de congestion, pour ensuite recommencer en Congestion Avondance au niveau du ssthresh avec une évolution linéaire. Et pour le paquet perdu on va faire du Fast retransmit.



## Fast retransmit & fast recovery
Lorsque nous avons une perdre de paquet, TCP nous propose un procédure pour régler ces soucis au plus vite en ralentissant un minimum la connexion. Pour faire cela il va utiliser le fast retransmit et puis le fast recovery.

### Fast retransmit
Comme dit plus haut en cas de perte de paquet et que donc le client ne reçoit pas un paquet, le protocole TCP va utiliser l'algorithme fast retransmit pour régler ce soucis. Habituellement à la suite des réceptions de paquet TCP le client va toujours répondre par une ACK avec jusqu'à quel paquet il a reçu dans l'ordre. Mais un cas de manque d'un paquet il va devoir en informer "l'envoyeur" et pour faire cela il va suivre un règle bien spécifique que je vais vous expliquer par un exemple : 

Nous avons par exemple un premier paquet (N°1) qui arrive chez le client, celui-ci répond avec un ACK qui précise le numéro du segment pour dire qu'il l'a bien reçu le segment N°1. Ensuite le client va recevoir non pas le second segment mais le troisième segment (N°3), le client va donc répondre avec un ACK Dup avec le numéro du dernier segment valide reçu qui est le N°1. le serveur qui envoie les segments le remarque mais n'en fait pas gaffe car c'est seulement le premier et que le segment N°2 pourrait juste être plus lent à arriver, donc celui-ci envois le segment N°4. Mais le client n'a toujours pas reçu le 2 alors qu'il reçoit le N°4, il va donc renvoyer un ACK Dup avec le numéro de segment 2. Ceci va continuer pour le segment 5 sauf que du côté client, à la troisième réception d'un ACK nommé DUP avec encore le même numéro de segment, celui-ci va comprendre qu'il doit renvoyer le segment suivant (N°2) en Fast Retransmission et c'est ce qu'il va faire.

voici un autre exemple imagé plus image trouvé sur internet : 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/be2de8fc-a8c9-4e12-be25-40adaed3532c)

Et voici une analyse Wireshrark de ce phénomène: 

![image](https://github.com/gaggaetan/EPHEC-Dev-II-personnel/assets/104975033/11c63365-c78d-408d-a18a-85d4ae8970ac)

Dans cette trace Wireshrark, nous pouvons voir que de segments Wireshark sont envoyer sans soucis jusqu'à ce que Wireshrark nous met en évidence au N°6946 que le segment avant n'a pas été reçu et qu'il y a donc un saut dans la suite des segment qu'il est sensé recevoir. Suite à cela le de nouveau segment son envoyer avec les informations au client. On peut continuer avec les ACK des premier segment TCP envoyer. Mais au N°6955 on peut voir que le client envois un ACK Dup suite au manque d'un segment dans les données. Ce ACK Dup va avoir comme N° de segment le dernier dans la liste qui est es correct (=> d'un point de vue de l'ordre de réception) qui est N°686410. Les 2 ACK suivant vont être identique car le client ne va pas recevoir entre temps le segment manquant. Suite à ces 3 ACK Dup avec le même numéro de segment, le protocole TCP va comprendre qu'il faut renvoyer le segment suivant au numéro qu'il voit dans les ACK Dup. On peut voir cela avec le segment avec le N°6961 qui est un fast retransmission avec le segment perdu.

### Fast recovery
Le fast recovery s'effectue à la suite d'un paquet fast retransmission. Celui-ci est effectuer du côté de celui qui envoie les paquets TCP et va attendre qu'un ACK du fast retransmission arrive pour confirmer que le client à bien reçu le segment qui s'était perdu. Si celui-ci arrive, il va alors faire en sorte de passer en mode Congestion Avoidance sans passer par le slow start. Cela permet de directement envoyer un nombre conséquent de paquets.  Par contre si aucun ACK n'est reçu, la transmission recommencera en mode slow start pour par le suite si tout se passe bien aller en mode Congestion Avoidance.



# Bibliography

- Anand Seetharam. (2019, 17 juin). TCP Congestion Control [Vidéo]. YouTube. https://www.youtube.com/watch?v=kRS4J-m5n04
- Contributeurs aux projets Wikimedia. (2002, 26 juillet). Transmission Control Protocol — Wikipédia. Wikipédia, l'encyclopédie libre. [https://fr.wikipedia.org/wiki/Transmission_Control_Protocol#:~:text=Le%20démarrage%20lent%20du%20TCP,(appelée%20fenêtre%20de%20réception)](https://fr.wikipedia.org/wiki/Transmission_Control_Protocol#:~:text=Le%20d%C3%A9marrage%20lent%20du%20TCP,(appel%C3%A9e%20fen%C3%AAtre%20de%20r%C3%A9ception))
- Contributeurs aux projets Wikimedia. (2008, 18 juin). Algorithme TCP — Wikipédia. Wikipédia, l'encyclopédie libre. https://fr.wikipedia.org/wiki/Algorithme_TCP
- Donnelly, J. (s. d.). Congestion du réseau (pourquoi vos transferts de fichiers sont lents) - MASV. MASV. https://massive.io/fr/transfert-de-fichiers/congestion-reseau-transferts-de-fichiers-lents/#network-congestion
- E, B. (s. d.). RFC 5681 : TCP Congestion Control. IETF Datatracker. https://datatracker.ietf.org/doc/html/rfc5681#section-4
- Ghassan, D. (s. d.). Exploration and evaluation of traditional TCP congestion control techniques. https://www.researchgate.net/figure/Fast-retransmit-mechanism-of-Tahoe_fig1_257517254.
- Jean-Patrick, G. (s. d.). TCP/IP Protocole de transport (Université de Lyon). PDF. https://perso.univ-lyon1.fr/jean-patrick.gelas/img/tcp.pdf
- TenDotOne. (2023, 16 mai). TCP Congestion Control Explained Part - 2 [Wireshark ] Algorithm |Slow Start | Congestion Avoidance [Vidéo]. YouTube. https://www.youtube.com/watch?v=luF5MWuw1DY
- W. Eddy, E. (s. d.). RFC 9293 : Transmission Control Protocol (TCP). » RFC Editor. https://www.rfc-editor.org/rfc/rfc9293.html#name-tcp-congestion-control
 