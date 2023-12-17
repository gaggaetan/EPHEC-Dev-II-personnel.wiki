### Qu'est ce que la congestion d'un réseau ?

La congestion d'un réseau se dissigne une détérioration d'un réseau sur sa rapidité à faire passer des paquets et à les amener à sa destination. La détérioration du réseau peut se signaler sur la perte de paquet réseau ou encore de ralentissement dans le transmission du à un encombrement/surcharge du trafic. Ces soucis peuvent arriver du à une bande passante trop petite pour le nombre d'utilisateur, des routeurs trop lent par rapport à la quantité de paquet qu'il doit router,..

Pour résoudre ce soucis, de nombreux protocoles on mis des choses en place pour évité ces soucis et toujours communiquer en toute fluidité sur le réseau. Pour montrer cela nous allons analyser le protocole TCP et ses différentes façons d'éviter la congestion.

### TCP et la congestion d'un réseau

Comme dit plus haut, le protocole TCP à mis en place de nombreuses façons d'éviter la congestion sur en réseau. Nous allons ici passer en revue les _X__ logique qui sont mis en place par TCP : 

## Slow start & congestion Avondance :
Nous allons dans cette partie parler de slow start et de la congestion Avondance qui sont 2 phrases d'envois du nombre de paquets que TCP enovois. Plus concrètement, chaque connexion TCP va commencer par une phrase de slow start. 

La phases Slow start de TCP permet après le "hand chacke" (SYN, SYNACK et SYN) à l'ouverture de liaison de définir la quantité de paquet qu'il va pouvoir envoyer à la suite. Pour cela, lors du "hand chacke", les deux appareils se seront partager la plus grand taille qu'un MSS (= paquet) peut faire pour eux 
pour ensuite un envoyer un nombre X de MMS au client. le nombre de MMS est défini par la valeur du cwnd qui vaut :
- 2 si SMSS > 2190 octets
- 3 si 1095 octets < SMSS <= 2190 octets
- 4 si SMSS <= 1095 octets
Donc en conclusion au plus le nombres d'octets max dans un paquet est petit au plus on va envoyer de paquet différent en un coup au client au premier envois.
# slow start
Une fois défini le nombre de paquet que l'on va envoyer et de données par paquet la premiere fois,  l'algoryme du slow start va prendre le relais. pour cela une fois les x MMS  envoyer, le client va dire par un ack s'il à tout bien reçu. si ce ack est reçu, alors le nombre de MMS va doubler pour le prochain envois. tout ceci va continuer jusqu'à ce que le client signifie par un ack qu'il n'a pas recu tout les paquet (donc il y a de la congestion), à partir de ce moment la, on va diviser le nombre de MMS par deux pour revenir à la dernière situation qui avait fonctionner pour ensuite passer en mode congestion Avondance.

Voila une explication avec une trace Wireshrark :





fast retransmit, and fast recovery


https://perso.univ-lyon1.fr/jean-patrick.gelas/img/tcp.pdf
https://fr.wikipedia.org/wiki/Transmission_Control_Protocol#:~:text=Le%20d%C3%A9marrage%20lent%20du%20TCP,(appel%C3%A9e%20fen%C3%AAtre%20de%20r%C3%A9ception).
https://datatracker.ietf.org/doc/html/rfc5681#section-1
https://www.rfc-editor.org/rfc/rfc9293.html#name-tcp-congestion-control
https://massive.io/fr/transfert-de-fichiers/congestion-reseau-transferts-de-fichiers-lents/#network-congestion
https://www.youtube.com/watch?v=kRS4J-m5n04&ab_channel=AnandSeetharam
 