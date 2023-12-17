## Qu'est ce que la congestion d'un réseau ?

La congestion d'un réseau se dissigne une détérioration d'un réseau sur sa rapidité à faire passer des paquets et à les amener à sa destination. La détérioration du réseau peut se signaler sur la perte de paquet réseau ou encore de ralentissement dans le transmission du à un encombrement/surcharge du trafic. Ces soucis peuvent arriver du à une bande passante trop petite pour le nombre d'utilisateur, des routeurs trop lent par rapport à la quantité de paquet qu'il doit router,..

Pour résoudre ce soucis, de nombreux protocoles on mis des choses en place pour évité ces soucis et toujours communiquer en toute fluidité sur le réseau. Pour montrer cela nous allons analyser le protocole TCP et ses différentes façons d'éviter la congestion.

## TCP et la congestion d'un réseau

Comme dit plus haut, le protocole TCP à mis en place de nombreux façon d'éviter la congestion sur en réseau. Nous allons ici passer en revue le _X__ logique qui sont mis en place par TCP : 

slow
   start, congestion avoidance, fast retransmit, and fast recovery


https://perso.univ-lyon1.fr/jean-patrick.gelas/img/tcp.pdf
https://fr.wikipedia.org/wiki/Transmission_Control_Protocol#:~:text=Le%20d%C3%A9marrage%20lent%20du%20TCP,(appel%C3%A9e%20fen%C3%AAtre%20de%20r%C3%A9ception).
https://datatracker.ietf.org/doc/html/rfc5681#section-1
https://www.rfc-editor.org/rfc/rfc9293.html#name-tcp-congestion-control
https://massive.io/fr/transfert-de-fichiers/congestion-reseau-transferts-de-fichiers-lents/#network-congestion
https://www.youtube.com/watch?v=kRS4J-m5n04&ab_channel=AnandSeetharam
 